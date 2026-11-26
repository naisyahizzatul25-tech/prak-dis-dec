# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

## Modul 8: Arsitektur Microservices untuk Sistem Terdistribusi

**Nama:** Naisyah Izzatul Jannah K.  
**NIM:** 255410040  
**Prodi:** Informatika (IF 1) - Universitas Teknologi Digital Indonesia (UTDI)  
**Mata Kuliah:** Praktikum Sistem Terdistribusi dan Terdesentralisasi   

---

## 1. Tujuan Praktikum

1. Memahami konsep arsitektur *Microservices* dalam sistem terdistribusi yang memisahkan antarmuka pengguna (*frontend*) dengan layanan penyedia data (*backend*)[cite: 9].
2. Mampu menyiapkan lingkungan pengembangan Python modern menggunakan *package manager* `uv` dan *virtual environment* (`.venv`) di WSL[cite: 9, 17].
3. Mampu merancang dan membuat basis data relasional menggunakan SQLite3[cite: 13, 17].
4. Mampu membangun layanan RESTful API menggunakan pustaka **FastAPI** dan **SQLModel** untuk menghubungkan aplikasi Python dengan SQLite[cite: 9, 17].
5. Mampu menguji *endpoint* REST API dan memverifikasi respons data JSON menggunakan `curl` maupun web browser[cite: 15, 16, 17].

---

## 2. Dasar Teori

### 2.1 Arsitektur Microservices
**Microservices** adalah gaya arsitektur pengembangan perangkat lunak di mana sebuah aplikasi besar dipecah menjadi sekumpulan layanan (*services*) kecil yang independen, terfokus pada satu fungsi bisnis tertentu, dan berkomunikasi melalui protokol jaringan ringan seperti HTTP/REST API, GraphQL, atau gRPC[cite: 9].

### 2.2 FastAPI & SQLModel
- **FastAPI**: *Framework* web modern dan berkinerja tinggi berbasis Python untuk membangun API berdasarkan standar OpenAPI dan JSON Schema dengan validasi tipe data otomatis[cite: 9].
- **SQLModel**: Pustaka Python yang menggabungkan kemudahan **Pydantic** dan kekuatan **SQLAlchemy** untuk berinteraksi dengan database SQL menggunakan objek Python (ORM) tanpa perlu menulis kueri SQL mentah secara berulang[cite: 9, 11].
- **SQLite**: Sistem manajemen basis data relasional (*RDBMS*) ringan berbasis berkas (*file-based*) yang tidak memerlukan proses server terpisah[cite: 13].

---

## 3. Langkah Praktikum

### Tahap 1: Prasyarat & Persiapan Lingkungan di WSL

Memeriksa versi *package manager* `uv` yang terpasang pada sistem operasi Ubuntu WSL:

uv --version

<img width="940" height="93" alt="image" src="https://github.com/user-attachments/assets/3a69137e-70c6-4e39-9dfd-d9ffb49fcac4" />
*Gambar 1: Verifikasi versi uv (0.13.6) pada terminal WSL.*

**Penjelasan Gambar 1:**
Perintah `uv --version` memastikan bahwa tool `uv` telah terpasang dan siap digunakan untuk mengelola versi Python serta paket dependensi proyek dengan cepat[cite: 9, 17].

Membuat direktori kerja praktikum `~/prak-dis-dec/modul-08` dan memeriksa daftar versi interpreter Python yang tersedia:

mkdir -p ~/prak-dis-dec/modul-08
cd ~/prak-dis-dec/modul-08
uv python list


<img width="940" height="604" alt="image" src="https://github.com/user-attachments/assets/08976d0e-4a52-453b-897b-9cecd7324464" />
*Gambar 2: Pembuatan folder kerja modul-08 dan pengecekan daftar interpreter Python melalui uv python list.*

**Penjelasan Gambar 2:**
Direktori `~/prak-dis-dec/modul-08` disiapkan sebagai ruang kerja terisolasi, dan `uv python list` mengonfirmasi ketersediaan **CPython 3.14.4** (`/usr/bin/python3.14`) pada sistem[cite: 10, 17].

Membuat lingkungan virtual (`.venv`) menggunakan `uv venv` dan mengaktifkannya:

uv venv
source .venv/bin/activate


<img width="940" height="141" alt="image" src="https://github.com/user-attachments/assets/678ca37e-bb4e-4641-8f7f-89e7ece25f98" />
*Gambar 3: Pembuatan lingkungan virtual .venv menggunakan Python 3.14.4 dan aktivasi environment (modul-08).*

**Penjelasan Gambar 3:**
Perintah `uv venv` membentuk direktori isolasi `.venv` dengan interpreter Python 3.14.4[cite: 10, 17]. Setelah perintah `source .venv/bin/activate` dijalankan, prompt terminal berubah menampilkan awalan `(modul-08)` sebagai tanda lingkungan virtual telah aktif[cite: 17].

Menginstal pustaka `fastapi[standard]` dan `sqlmodel` ke dalam *virtual environment*:

uv pip install "fastapi[standard]" sqlmodel


<img width="940" height="943" alt="image" src="https://github.com/user-attachments/assets/5a4d92d4-d485-41d3-9f11-89d5359a7c28" />
*Gambar 4: Proses instalasi 61 paket dependensi termasuk fastapi, sqlmodel, sqlalchemy, pydantic, dan uvicorn.*

**Penjelasan Gambar 4:**
Perintah `uv pip install "fastapi[standard]" sqlmodel` mengunduh dan memasang seluruh paket yang diperlukan untuk menjalankan server web ASGI (`uvicorn`), kerangka kerja API (`fastapi`), dan pustaka ORM (`sqlmodel` serta `sqlalchemy`)[cite: 11, 17].

Memeriksa ketersediaan utilitas `sqlite3` dan `curl` di terminal WSL:

sqlite3 --version
curl --version


<img width="940" height="185" alt="image" src="https://github.com/user-attachments/assets/4296e523-1309-4901-bdc6-905e7e4eeb52" />
*Gambar 5: Verifikasi utilitas curl (8.18.0) serta deteksi bahwa paket sqlite3 belum terinstal di sistem.*

**Penjelasan Gambar 5:**
Hasil pemeriksaan menunjukkan `curl` versi 8.18.0 sudah tersedia, sedangkan `sqlite3` belum terpasang sehingga perlu diinstal terlebih dahulu melalui manajer paket `apt`[cite: 17].

Memperbarui indeks paket dan menginstal `sqlite3` serta `curl`:

sudo apt update && sudo apt install -y sqlite3 curl


<img width="940" height="875" alt="image" src="https://github.com/user-attachments/assets/eaf2445f-ba6f-4f87-8102-686aa597ee11" />
*Gambar 6: Proses pembaruan repositori dan instalasi paket sqlite3 versi 3.46.1 di Ubuntu WSL.*

**Penjelasan Gambar 6:**
Perintah `sudo apt install -y sqlite3 curl` berhasil menginstal mesin database command-line `sqlite3` agar dapat digunakan untuk membuat berkas basis data lokal[cite: 17].

---

### Tahap 2: Latihan Contoh Modul (`departemen-sdm.db` & `service.py`)

Membuat berkas database `departemen-sdm.db`, mendefinisikan struktur tabel `sdm`, memasukkan 3 data karyawan awal, dan menampilkan isinya:

rm -f departemen-sdm.db
sqlite3 departemen-sdm.db

CREATE TABLE sdm (id INTEGER PRIMARY KEY, npp CHAR(6), nama VARCHAR(50));
INSERT INTO sdm (npp, nama) VALUES ('112233', 'Karyawan 1');
INSERT INTO sdm (npp, nama) VALUES ('223344', 'Karyawan 2');
INSERT INTO sdm (npp, nama) VALUES ('334455', 'Karyawan 3');
SELECT * FROM sdm;


<img width="940" height="875" alt="image" src="https://github.com/user-attachments/assets/16d268d0-98ac-40d0-9815-6ead65965453" />
*Gambar 7: Input kueri pembuatan tabel sdm dan penyisipan tiga baris data pada SQLite.*


<img width="940" height="286" alt="image" src="https://github.com/user-attachments/assets/fe0701bd-8f54-4f0f-9bc9-1871d8a97976" />
*Gambar 8: Output kueri SELECT * FROM sdm yang menampilkan 3 record data karyawan yang berhasil disimpan.*

**Penjelasan Gambar 7 & 8:**
Tabel `sdm` berhasil dibuat dengan kolom `id` sebagai *primary key*, `npp` bertipe `CHAR(6)`, dan `nama` bertipe `VARCHAR(50)`[cite: 13, 17]. Kueri `SELECT` memverifikasi ketiga baris data telah tersimpan di dalam berkas `departemen-sdm.db`[cite: 13, 17].

Membuat file layanan RESTful API bernama `service.py` menggunakan FastAPI dan SQLModel:

cat << 'EOF' > service.py
from typing import List
from fastapi import Depends, FastAPI
from sqlmodel import Field, Session, SQLModel, create_engine, select


class Sdm(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    npp: str
    nama: str


engine = create_engine("sqlite:///departemen-sdm.db")


def get_session():
    with Session(engine) as session:
        yield session


app = FastAPI()


@app.get("/sdm/", response_model=List[Sdm])
def read_sdm(session: Session = Depends(get_session)):
    statement = select(Sdm)
    results = session.exec(statement).all()
    return results
EOF


<img width="940" height="620" alt="image" src="https://github.com/user-attachments/assets/ac4b1cd8-8513-4c78-b3b5-a27ebe367d1a" />
*Gambar 9: Penulisan kode layanan FastAPI dan model ORM SQLModel ke dalam berkas service.py.*

**Penjelasan Gambar 9:**
Skrip `service.py` memetakan tabel `sdm` ke dalam kelas model Python `Sdm`, menghubungkan aplikasi ke `sqlite:///departemen-sdm.db`, serta menyediakan *endpoint* HTTP `GET /sdm/` untuk mengambil seluruh data dalam format JSON[cite: 13, 14, 15, 17].

Menjalankan server Uvicorn dan menguji *endpoint* `/sdm/` menggunakan `curl`:

uvicorn service:app --reload
curl http://127.0.0.1:8000/sdm/


<img width="940" height="154" alt="image" src="https://github.com/user-attachments/assets/d4586f34-99f6-4ca3-8845-e12880c2016c" />
*Gambar 10: Respons JSON dari endpoint http://127.0.0.1:8000/sdm/ yang menampilkan seluruh data karyawan.*

**Penjelasan Gambar 10:**
Permintaan HTTP GET melalui `curl http://127.0.0.1:8000/sdm/` berhasil mengembalikan array JSON berisi tiga data karyawan dari database SQLite[cite: 16, 17].

---

### Tahap 3: Pengerjaan Tugas Modul (Studi Kasus Inventaris Barang)

#### Tugas 1: Membuat Tabel Baru (`inventaris.db` / Tabel `barang`)
Membuat database baru bernama `inventaris.db` dengan tabel `barang` yang memiliki 1 *primary key* serta mencakup lima tipe data berbeda (`INT`, `CHAR`, `VARCHAR`, `BOOLEAN`, dan `FLOAT`):

sqlite3 inventaris.db << 'EOF'
CREATE TABLE barang (
    id INTEGER PRIMARY KEY,
    jumlah_stok INT NOT NULL,
    kode_rak CHAR(5) NOT NULL,
    nama_barang VARCHAR(100) NOT NULL,
    tersedia BOOLEAN NOT NULL,
    harga_satuan FLOAT NOT NULL
);
.quit
EOF

<img width="940" height="154" alt="image" src="https://github.com/user-attachments/assets/f7b96e3c-1c3b-4f33-a86a-c8050af35f2a" />
*Gambar 11: Pembuatan database inventaris.db dan tabel barang dengan kombinasi tipe data INT, CHAR, VARCHAR, BOOLEAN, dan FLOAT.*

**Penjelasan Gambar 11:**
Skema tabel `barang` dirancang memenuhi seluruh spesifikasi tugas modul: `id` (`INTEGER PRIMARY KEY`), `jumlah_stok` (`INT`), `kode_rak` (`CHAR(5)`), `nama_barang` (`VARCHAR(100)`), `tersedia` (`BOOLEAN`), dan `harga_satuan` (`FLOAT`)[cite: 16, 17].

---

#### Tugas 2: Mengisikan 5 Data Menggunakan Script Python (`seed_barang.py`)
Membuat skrip Python `seed_barang.py` menggunakan SQLModel untuk menyisipkan 5 data awal ke dalam tabel `barang` dan mengeksekusinya:

cat << 'EOF' > seed_barang.py
from sqlmodel import Field, Session, SQLModel, create_engine, select


class Barang(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    jumlah_stok: int
    kode_rak: str
    nama_barang: str
    tersedia: bool
    harga_satuan: float


engine = create_engine("sqlite:///inventaris.db")


def seed_data() -> None:
    SQLModel.metadata.create_all(engine)

    data_awal = [
        Barang(
            jumlah_stok=25,
            kode_rak="A01-1",
            nama_barang="Kabel UTP Cat6",
            tersedia=True,
            harga_satuan=12500.5,
        ),
        Barang(
            jumlah_stok=10,
            kode_rak="A01-2",
            nama_barang="Switch 8 Port",
            tersedia=True,
            harga_satuan=245000.0,
        ),
        Barang(
            jumlah_stok=0,
            kode_rak="B02-1",
            nama_barang="Router Gigabit",
            tersedia=False,
            harga_satuan=520000.0,
        ),
        Barang(
            jumlah_stok=40,
            kode_rak="B02-2",
            nama_barang="Konektor RJ45 Pack",
            tersedia=True,
            harga_satuan=35000.75,
        ),
        Barang(
            jumlah_stok=8,
            kode_rak="C03-1",
            nama_barang="Access Point Indoor",
            tersedia=True,
            harga_satuan=680000.0,
        ),
    ]

    with Session(engine) as session:
        existing = session.exec(select(Barang)).all()
        if not existing:
            session.add_all(data_awal)
            session.commit()
            print("5 data barang berhasil ditambahkan.")
        else:
            print(f"Tabel sudah berisi {len(existing)} data. Tidak menambahkan duplikat.")


if __name__ == "__main__":
    seed_data()
EOF
python seed_barang.py


<img width="940" height="1061" alt="image" src="https://github.com/user-attachments/assets/df055d22-d68b-49e8-a969-cfe6aa993043" />
*Gambar 12: Pembuatan dan eksekusi script seed_barang.py yang berhasil memasukkan 5 data inventaris ke SQLite.*

**Penjelasan Gambar 12:**
Script `seed_barang.py` menggunakan sesi transaksi SQLModel (`session.add_all` dan `session.commit`) untuk menyimpan 5 record barang ke dalam `inventaris.db` dengan output konfirmasi `"5 data barang berhasil ditambahkan."`[cite: 17].

---

#### Tugas 3: Membuat RESTful API Endpoint (`tugas_api.py`)
Membuat berkas layanan API `tugas_api.py` yang menyediakan *endpoint* `GET /barang/` untuk menampilkan seluruh data inventaris:

cat << 'EOF' > tugas_api.py
from typing import List
from fastapi import Depends, FastAPI
from sqlmodel import Field, Session, SQLModel, create_engine, select


class Barang(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    jumlah_stok: int
    kode_rak: str
    nama_barang: str
    tersedia: bool
    harga_satuan: float


engine = create_engine("sqlite:///inventaris.db")


def get_session():
    with Session(engine) as session:
        yield session


app = FastAPI(title="API Inventaris Barang")


@app.get("/barang/", response_model=List[Barang])
def read_barang(session: Session = Depends(get_session)):
    statement = select(Barang)
    results = session.exec(statement).all()
    return results
EOF


<img width="940" height="633" alt="image" src="https://github.com/user-attachments/assets/bf27d8fd-a5fa-4df0-b9f8-6592fc775f0e" />
*Gambar 13: Penulisan kode layanan FastAPI tugas_api.py dengan endpoint GET /barang/.*

**Penjelasan Gambar 13:**
Berkas `tugas_api.py` mendefinisikan rute `@app.get("/barang/")` dengan skema respons `List[Barang]` sehingga seluruh tipe data (`int`, `str`, `bool`, `float`) otomatis diserialisasi menjadi format JSON yang valid[cite: 17].

---

#### Tugas 4: Menjalankan Server Tugas & Pengujian dengan `curl`
Menjalankan server API tugas (`uvicorn tugas_api:app --reload`) dan mengakses *endpoint* `/barang/` menggunakan `curl`:

uvicorn tugas_api:app --reload
curl http://127.0.0.1:8000/barang/

<img width="940" height="98" alt="image" src="https://github.com/user-attachments/assets/7582b349-b23b-4b30-928a-9c43b2c5b24e" />
*Gambar 14: Output JSON dari curl http://127.0.0.1:8000/barang/ yang menampilkan kelima data inventaris barang.*

**Penjelasan Gambar 14:**
Perintah `curl http://127.0.0.1:8000/barang/` berhasil mengambil dan menampilkan seluruh 5 item barang (Kabel UTP Cat6, Switch 8 Port, Router Gigabit, Konektor RJ45 Pack, dan Access Point Indoor) lengkap dengan atribut tipe data masing-masing dalam format JSON[cite: 17].

---

## 4. Kesimpulan

1. **Lingkungan Pengembangan Terisolasi**: Penggunaan `uv` dan `.venv` memudahkan pengelolaan dependensi Python 3.14.4, FastAPI, dan SQLModel tanpa mengganggu konfigurasi sistem utama di WSL[cite: 9, 10, 17].
2. **Integrasi ORM & Database**: Pustaka **SQLModel** terbukti efektif dalam menjembatani struktur tabel relasional **SQLite** dengan objek Python, baik untuk proses pengisian data (*seeding*) maupun pengambilan data (*querying*)[cite: 9, 17].
3. **Layanan Microservices REST API**: Layanan *backend* yang dibangun dengan **FastAPI** mampu mengekspos data dari basis data SQLite melalui *endpoint* HTTP (`GET /sdm/` dan `GET /barang/`) dalam format JSON standar yang siap dikonsumsi oleh aplikasi *frontend* maupun layanan terdistribusi lainnya[cite: 9, 16, 17].
