
blob:https://web.whatsapp.com/71e17bee-dbc2-4280-b6a2-7c049472b623

Berikut **rangkuman perintah Linux Ubuntu** yang terlihat pada gambar beserta **urutan lengkapnya** agar script backup dapat dijalankan dengan benar.

---

## ✅ **Perintah-perintah yang muncul pada gambar**

### 1. Membuat folder `project_backup`

```bash
mkdir project_backup
```

### 2. Masuk ke folder tersebut

```bash
cd project_backup
```

### 3. Membuat file script bernama `backup.sh`

```bash
nano backup.sh
```

### 4. Memberi izin eksekusi pada script

```bash
chmod +x backup.sh
```

### 5. Menjalankan script backup

```bash
./backup.sh
```

---

## 🛠️ **Script backup.sh yang benar (berdasarkan log error pada gambar)**

Masalah di gambar:
`find: '/home/nabilbouato/project_file_management': No such file or directory`

Artinya direktori sumber tidak ada.
Berikut contoh script backup yang benar:

```bash
#!/bin/bash

SOURCE_DIR="$HOME/project_file_management"
BACKUP_DIR="$HOME/project_backup"
DATE=$(date +"%Y%m%d_%H%M%S")
OUTPUT="backup_$DATE.tar.gz"

if [ ! -d "$SOURCE_DIR" ]; then
    echo "Backup gagal: direktori sumber tidak ditemukan."
    exit 1
fi

tar -czvf "$BACKUP_DIR/$OUTPUT" "$SOURCE_DIR"
echo "Backup berhasil: $OUTPUT"
```

---

## ✔️ **Cara pakai ulang lengkap**

```bash
cd ~
mkdir project_backup
cd project_backup
nano backup.sh    # paste script di atas
chmod +x backup.sh
./backup.sh
```

---

Jika kamu ingin, aku bisa **perbaiki script**, **buat versi otomatis harian (cronjob)**, atau **buat versi restore backup**.
