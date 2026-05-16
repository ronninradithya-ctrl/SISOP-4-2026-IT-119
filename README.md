# SISOP-4-2026-IT-119

Praktikum Sistem Operasi Modul 4 — FUSE (Filesystem in Userspace)

---

# Soal 1 — Save Asisten Kenz

## Deskripsi Soal

Sebastian menemukan flashdisk milik Mas Amba yang berisi file perjalanan ekspedisi menuju Petilasan Puncak Gunung Kawi.  
Di dalam flashdisk tersebut terdapat 7 file teks (`1.txt` sampai `7.txt`) yang masing-masing berisi petunjuk lokasi Asisten Kenz.

Tugas pada soal ini adalah membuat filesystem virtual menggunakan **FUSE (Filesystem in Userspace)** dengan program bernama `kenz_rescue.c`.

Program harus:

- Melakukan mount folder `amba_files/`
- Bersifat **passthrough filesystem**
- Menambahkan file virtual bernama `tujuan.txt`
- Isi `tujuan.txt` merupakan gabungan seluruh baris yang mengandung `"KOORD:"` dari file `1.txt` sampai `7.txt`

---

# Struktur Folder

```bash
praktikum_modul_4/
└── soal_1/
    ├── kenz_rescue.c
    ├── kenz_rescue
    ├── mnt/
    └── ../amba_files/
        ├── 1.txt
        ├── 2.txt
        ├── 3.txt
        ├── 4.txt
        ├── 5.txt
        ├── 6.txt
        └── 7.txt
```

---

# Step by Step Pengerjaan

## 1. Install Dependency FUSE

```bash
sudo apt update
sudo apt install fuse libfuse-dev -y
```

### Fungsi

Menginstall library FUSE agar program filesystem dapat dibuat dan dijalankan.

---

## 2. Membuat Folder Project

```bash
mkdir -p ~/praktikum_modul_4/soal_1
cd ~/praktikum_modul_4/soal_1
```

### Fungsi

Membuat workspace untuk pengerjaan soal.

---

## 3. Menyiapkan File `amba_files`

File `amba_files` tetap berada di:

```bash
~/praktikum_modul_4/amba_files
```

Isi folder:

```bash
ls ~/praktikum_modul_4/amba_files
```

Output:

```bash
1.txt  2.txt  3.txt  4.txt  5.txt  6.txt  7.txt
```

---

## 4. Membuat File `kenz_rescue.c`

```bash
nano kenz_rescue.c
```

Paste source code FUSE ke dalam file tersebut.

Simpan:

```bash
CTRL + O
ENTER
CTRL + X
```

---

# Source Code `kenz_rescue.c`

```c
#define FUSE_USE_VERSION 28

#include <fuse.h>
#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <fcntl.h>
#include <stdlib.h>
#include <unistd.h>
#include <dirent.h>

static const char *source_dir = "../amba_files";

static int do_getattr(const char *path, struct stat *st)
{
    memset(st, 0, sizeof(struct stat));

    if (strcmp(path, "/") == 0) {
        st->st_mode = S_IFDIR | 0755;
        st->st_nlink = 2;
        return 0;
    }

    if (strcmp(path, "/tujuan.txt") == 0) {
        st->st_mode = S_IFREG | 0444;
        st->st_nlink = 1;
        st->st_size = 1024;
        return 0;
    }

    char real[1024];
    snprintf(real, sizeof(real), "%s%s", source_dir, path);

    if (stat(real, st) == -1)
        return -ENOENT;

    return 0;
}

static int do_readdir(const char *path, void *buf,
                      fuse_fill_dir_t filler,
                      off_t offset,
                      struct fuse_file_info *fi)
{
    (void) offset;
    (void) fi;

    if (strcmp(path, "/") != 0)
        return -ENOENT;

    filler(buf, ".", NULL, 0);
    filler(buf, "..", NULL, 0);

    DIR *dp;
    struct dirent *de;

    dp = opendir(source_dir);

    if (dp == NULL)
        return -ENOENT;

    while ((de = readdir(dp)) != NULL) {
        filler(buf, de->d_name, NULL, 0);
    }

    closedir(dp);

    filler(buf, "tujuan.txt", NULL, 0);

    return 0;
}

static int do_open(const char *path, struct fuse_file_info *fi)
{
    if (strcmp(path, "/tujuan.txt") == 0)
        return 0;

    char real[1024];
    snprintf(real, sizeof(real), "%s%s", source_dir, path);

    int fd = open(real, O_RDONLY);

    if (fd == -1)
        return -ENOENT;

    close(fd);

    return 0;
}

static int do_read(const char *path, char *buf,
                   size_t size, off_t offset,
                   struct fuse_file_info *fi)
{
    (void) fi;

    if (strcmp(path, "/tujuan.txt") == 0) {

        char content[4096] = "";

        for (int i = 1; i <= 7; i++) {

            char file[1024];
            snprintf(file, sizeof(file),
                     "%s/%d.txt", source_dir, i);

            FILE *fp = fopen(file, "r");

            if (!fp)
                continue;

            char line[1024];

            while (fgets(line, sizeof(line), fp)) {

                if (strstr(line, "KOORD:") != NULL) {
                    strcat(content, line);
                }
            }

            fclose(fp);
        }

        size_t len = strlen(content);

        if (offset < len) {

            if (offset + size > len)
                size = len - offset;

            memcpy(buf, content + offset, size);

        } else {
            size = 0;
        }

        return size;
    }

    char real[1024];
    snprintf(real, sizeof(real), "%s%s", source_dir, path);

    int fd = open(real, O_RDONLY);

    if (fd == -1)
        return -ENOENT;

    int res = pread(fd, buf, size, offset);

    if (res == -1)
        res = -errno;

    close(fd);

    return res;
}

static struct fuse_operations kenz_rescue_ops = {
    .getattr = do_getattr,
    .readdir = do_readdir,
    .open    = do_open,
    .read    = do_read,
};

int main(int argc, char *argv[])
{
    return fuse_main(argc, argv,
                     &kenz_rescue_ops, NULL);
}
```

---

# Penjelasan Code

| Bagian Code | Penjelasan |
|---|---|
| `#define FUSE_USE_VERSION 28` | Menggunakan FUSE API versi 2.8 |
| `source_dir` | Menyimpan lokasi asli file `amba_files` |
| `do_getattr()` | Mengatur metadata file dan folder |
| `do_readdir()` | Menampilkan isi direktori saat menjalankan `ls` |
| `do_open()` | Membuka file saat diakses |
| `do_read()` | Membaca isi file |
| `tujuan.txt` | File virtual yang dibuat secara otomatis |
| `strstr(line, "KOORD:")` | Mengecek apakah baris mengandung koordinat |
| `strcat(content, line)` | Menggabungkan semua koordinat |
| `pread()` | Membaca file asli dari `amba_files` |
| `fuse_main()` | Menjalankan filesystem FUSE |

---

# Compile Program

```bash
gcc -D_FILE_OFFSET_BITS=64 -o kenz_rescue kenz_rescue.c -lfuse
```

### Fungsi

Mengcompile source code menjadi executable bernama:

```bash
kenz_rescue
```

---

# Membuat Mount Point

```bash
mkdir mnt
```

### Fungsi

Folder `mnt` digunakan sebagai tempat mount filesystem virtual.

---

# Menjalankan FUSE

```bash
./kenz_rescue ../amba_files mnt
```

Jika berhasil, terminal akan terlihat diam karena FUSE sedang berjalan.

---

# Verifikasi Hasil

Buka terminal baru lalu masuk kembali:

```bash
cd ~/praktikum_modul_4/soal_1
```

---

## 1. Melihat Isi Mount

```bash
ls mnt
```

Output:

```bash
1.txt
2.txt
3.txt
4.txt
5.txt
6.txt
7.txt
tujuan.txt
```

---

## 2. Membaca File Virtual

```bash
cat mnt/tujuan.txt
```

Output:

```bash
KOORD: ....
KOORD: ....
KOORD: ....
```

---

## 3. Mengecek Passthrough

```bash
diff mnt/1.txt ../amba_files/1.txt
```

Jika tidak ada output berarti file identik.

---

# Unmount Filesystem

```bash
fusermount -u mnt
```

### Fungsi

Menghentikan filesystem FUSE.

---

# Error yang Pernah Terjadi

| Error | Penyebab | Solusi |
|---|---|---|
| `macro "fuse_main" requires 4 arguments` | Menggunakan FUSE versi baru | Tambahkan `NULL` pada `fuse_main()` |
| `Please add -D_FILE_OFFSET_BITS=64` | Flag compile kurang | Tambahkan `-D_FILE_OFFSET_BITS=64` |
| `Transport endpoint is not connected` | Mount crash | Jalankan `fusermount -u mnt` |
| `ls: cannot access 'mnt'` | Mount belum aktif | Jalankan ulang FUSE |
| `Function not implemented` | Menghapus mount point saat masih mounted | Unmount dulu menggunakan `fusermount -u mnt` |
| `fuse: invalid argument 'mnt'` | Argumen mount salah | Gunakan `./kenz_rescue ../amba_files mnt` |
| `fuse.h: No such file or directory` | Library FUSE belum terinstall | Install `libfuse-dev` |

---

# Cara Menjalankan Ulang

## Jalankan

```bash
cd ~/praktikum_modul_4/soal_1

mkdir -p mnt

./kenz_rescue ../amba_files mnt
```

---

## Stop

```bash
fusermount -u mnt
```

---

# Hasil Akhir

Program berhasil:

- Membuat filesystem virtual menggunakan FUSE
- Menampilkan file asli dari `amba_files`
- Membuat file virtual `tujuan.txt`
- Menggabungkan seluruh koordinat dari file asli
- Menjalankan passthrough filesystem dengan benar

---
