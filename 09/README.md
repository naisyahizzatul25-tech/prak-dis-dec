
# Laporan Praktikum Sistem Terdistribusi dan Terdesentralisasi

## Laporan Praktikum Modul 9: Arsitektur Microservices untuk Sistem Terdistribusi (GraphQL dan gRPC)

**Nama:** Naisyah Izzatul Jannah K.  
**NIM:** 255410040  
**Prodi:** Informatika (IF 1) - Universitas Teknologi Digital Indonesia (UTDI)  
**Mata Kuliah:** Praktikum Sistem Terdistribusi dan Terdesentralisasi   

---

## 1. Tujuan Praktikum

1. Memahami konsep komunikasi antar layanan pada arsitektur *Microservices* menggunakan protokol **GraphQL** dan **gRPC**.
2. Mampu menyiapkan lingkungan terisolasi menggunakan `uv` dan *virtual environment* (`.venv`) untuk masing-masing komponen *server* dan *client*.
3. Mampu membangun layanan **GraphQL Server** menggunakan pustaka `strawberry-graphql` serta melakukan *query* melalui GraphiQL Explorer maupun script `gql` client.
4. Mampu mendefinisikan skema kontrak layanan menggunakan **Protocol Buffers** (`.proto`), mengompilasinya menjadi *stub* Python, serta membangun **gRPC Server** dan **gRPC Client**.
5. Mampu mengimplementasikan layanan GraphQL dan gRPC pada studi kasus baru (database `inventaris.db` / tabel `barang`).

---

## 2. Dasar Teori

### 2.1 GraphQL
**GraphQL** adalah bahasa *query* (*query language*) untuk API dan *runtime* sisi server untuk mengeksekusi *query* tersebut menggunakan sistem tipe data yang telah didefinisikan. Berbeda dengan REST API yang memiliki banyak *endpoint*, GraphQL biasanya hanya menyediakan satu *endpoint* (`/graphql`) di mana klien dapat meminta struktur data yang spesifik sesuai kebutuhan (*no over-fetching or under-fetching*).

### 2.2 gRPC & Protocol Buffers
**gRPC (gRPC Remote Procedure Calls)** adalah kerangka kerja RPC modern berkinerja tinggi berbasis HTTP/2. gRPC menggunakan **Protocol Buffers (Protobuf)** sebagai bahasa definisi antarmuka (*Interface Definition Language* / IDL) dan format serialisasi data biner yang ringkas serta cepat untuk komunikasi antara *client* dan *server*.

---

## 3. Langkah Praktikum

### Tahap 1: Siapkan Database `departemen-sdm.db` dan Folder Proyek

Membuat struktur direktori kerja `~/src` yang memisahkan folder `server` dan `client` untuk masing-masing layanan **GraphQL** dan **gRPC**:

mkdir -p ~/src/graphql/client ~/src/graphql/server ~/src/grpc/client ~/src/grpc/server

<img width="940" height="47" alt="image" src="https://github.com/user-attachments/assets/8f03a245-9bce-4bdf-af39-d477d0786380" />
*Gambar 1: Pembuatan hierarki folder proyek graphql dan grpc beserta subdirektori client dan server.*

**Penjelasan Gambar 1:**
Perintah `mkdir -p` membuat empat direktori terpisah agar lingkungan paket dependensi (*virtual environment*) antara sisi *server* dan *client* tidak saling bertabrakan.

Mencari lokasi berkas database `departemen-sdm.db` dari praktikum pertemuan sebelumnya:

find ~ /mnt/c/Users -name "departemen-sdm.db" 2>/dev/null

<img width="940" height="115" alt="image" src="https://github.com/user-attachments/assets/5fb0e051-4bfe-4e6f-90e5-93d2fd341888" />
*Gambar 2: Menemukan lokasi file departemen-sdm.db di direktori ~/prak-dis-dec/modul-08/.*

**Penjelasan Gambar 2:**
Perintah `find` mengonfirmasi bahwa file basis data `departemen-sdm.db` tersimpan pada path `/home/acer/prak-dis-dec/modul-08/departemen-sdm.db`.

Menyalin berkas `departemen-sdm.db` ke kedua direktori *server* (`graphql/server` dan `grpc/server`) serta memverifikasinya:

cp /home/acer/prak-dis-dec/modul-08/departemen-sdm.db ~/src/graphql/server/
cp /home/acer/prak-dis-dec/modul-08/departemen-sdm.db ~/src/grpc/server/
ls -la ~/src/graphql/server/departemen-sdm.db ~/src/grpc/server/departemen-sdm.db

<img width="940" height="82" alt="image" src="https://github.com/user-attachments/assets/b2ea3a5c-7379-47fb-bf77-22e3d6509b77" />
*Gambar 3: Menyalin file departemen-sdm.db ke direktori server GraphQL dan gRPC.*

<img width="940" height="68" alt="image" src="https://github.com/user-attachments/assets/e07db54e-fc56-43a1-9246-9b05eb29a4f8" />
*Gambar 4: Konfirmasi keberadaan file departemen-sdm.db (ukuran 8192 bytes) pada kedua folder server.*

**Penjelasan Gambar 3 & 4:**
Kedua layanan *server* membutuhkan akses langsung ke berkas SQLite `departemen-sdm.db` di direktori kerjanya masing-masing agar kueri ORM dapat berjalan dengan benar.

---

### Tahap 2: Pin Python dengan `uv` dan Siapkan `.venv` di 4 Folder

Mengunci (*pin*) versi interpreter Python ke `cpython-3.14.5-linux-x86_64-gnu` dan memeriksa daftar interpreter yang terpasang:

uv python pin cpython-3.14.5-linux-x86_64-gnu --managed-python
uv python list

<img width="940" height="480" alt="image" src="https://github.com/user-attachments/assets/c747fb70-1eb0-4b2d-8009-04fc60c2866d" />
*Gambar 5: Mengatur versi Python proyek ke cpython-3.14.5 dan melihat daftar interpreter di uv.*

**Penjelasan Gambar 5:**
Perintah `uv python pin` membuat berkas `.python-version` sehingga setiap lingkungan virtual baru otomatis menggunakan CPython 3.14.5.

Selanjutnya, membuat berkas `requirements.txt`, membuat `.venv`, dan menginstal dependensi di keempat folder proyek:

1. **Setup Environment Folder `~/src/graphql/server`**:

cd ~/src/graphql/server
deactivate 2>/dev/null || true
cat << 'EOF' > requirements.txt
strawberry-graphql
sqlmodel
EOF
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt

<img width="940" height="615" alt="image" src="https://github.com/user-attachments/assets/ddb04e72-7f66-4688-b36a-137e60825461" />
*Gambar 6: Pembuatan .venv dan instalasi paket strawberry-graphql serta sqlmodel pada graphql/server.*

2. **Setup Environment Folder `~/src/graphql/client`**:

cd ~/src/graphql/client
deactivate 2>/dev/null || true
cat << 'EOF' > requirements.txt
gql[aiohttp]
EOF
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt

<img width="940" height="667" alt="image" src="https://github.com/user-attachments/assets/c8052e7f-ba5b-4fed-8c06-31d2d03e78ab" />
*Gambar 7: Pembuatan .venv dan instalasi paket gql[aiohttp] pada graphql/client.*

3. **Setup Environment Folder `~/src/grpc/server`**:

cd ~/src/grpc/server
deactivate 2>/dev/null || true
cat << 'EOF' > requirements.txt
grpcio
grpcio-tools
sqlmodel
EOF
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt

<img width="940" height="608" alt="image" src="https://github.com/user-attachments/assets/2af1ea9b-0df3-49ac-a8ea-713a4612b261" />
*Gambar 8: Pembuatan .venv dan instalasi grpcio, grpcio-tools, serta sqlmodel pada grpc/server.*

4. **Setup Environment Folder `~/src/grpc/client`**:

cd ~/src/grpc/client
deactivate 2>/dev/null || true
cat << 'EOF' > requirements.txt
grpcio
grpcio-tools
EOF
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt

<img width="940" height="185" alt="image" src="https://github.com/user-attachments/assets/2bb9f17b-34a1-434c-bd2a-cbc147d4d11c" />
*Gambar 9: Instalasi paket grpcio dan grpcio-tools pada lingkungan virtual grpc/client.*

**Penjelasan Gambar 6 - 9:**
Setiap direktori memiliki isolasi `.venv` tersendiri dengan dependensi spesifik: `strawberry-graphql` untuk server GraphQL, `gql[aiohttp]` untuk klien GraphQL, serta `grpcio` dan `grpcio-tools` untuk layanan gRPC.

---

### Tahap 3: Jalankan GraphQL (Server & Client)

#### A. GraphQL Server (`~/src/graphql/server`)

Masuk ke direktori `~/src/graphql/server`, mengaktifkan `.venv`, memperbarui `requirements.txt` dengan paket `strawberry-graphql[cli]`, dan menginstal ulang dependensinya:

cd ~/src/graphql/server
source .venv/bin/activate
cat << 'EOF' > requirements.txt
strawberry-graphql[cli]
sqlmodel
EOF
uv pip install -r requirements.txt

<img width="940" height="79" alt="image" src="https://github.com/user-attachments/assets/2730b52a-1158-455e-be6f-92e20f0653b5" />
*Gambar 10: Aktivasi virtual environment pada direktori ~/src/graphql/server.*

<img width="940" height="536" alt="image" src="https://github.com/user-attachments/assets/4a341dd8-f03c-4abd-9159-398d5b4507b4" />
*Gambar 11: Instalasi paket strawberry-graphql[cli] beserta uvicorn dan typer.*

**Penjelasan Gambar 10 & 11:**
Ekstensi `[cli]` pada `strawberry-graphql` dibutuhkan agar perintah `strawberry dev` dapat digunakan untuk menjalankan server pengembangan beserta antarmuka GraphiQL Explorer.

Membuat skrip server GraphQL (`graphql-server.py`) yang mendefinisikan tipe objek `Sdm` dan resolver `get_sdms`:

cat << 'EOF' > graphql-server.py
import typing
import strawberry
from sqlmodel import Field, Session, SQLModel, create_engine, select


@strawberry.type
class Sdm(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    npp: str
    nama: str


engine = create_engine("sqlite:///departemen-sdm.db")


def get_sdms():
    with Session(engine) as session:
        statement = select(Sdm)
        results = session.exec(statement).all()
        return results


@strawberry.type
class Query:
    sdms: typing.List[Sdm] = strawberry.field(resolver=get_sdms)


schema = strawberry.Schema(query=Query)
EOF

<img width="940" height="584" alt="image" src="https://github.com/user-attachments/assets/edfe6019-6d87-4f6c-9529-df7efbb8d942" />
*Gambar 12: Penulisan kode skema Strawberry GraphQL dan koneksi SQLModel pada file graphql-server.py.*

**Penjelasan Gambar 12:**
Dekorator `@strawberry.type` memetakan model tabel SQLModel `Sdm` menjadi tipe skema GraphQL, sementara kelas `Query` mengekspos *field* `sdms` untuk mengambil daftar karyawan.

Menjalankan server GraphQL dan mengujinya melalui **GraphiQL Explorer** di browser pada alamat `http://localhost:8000/graphql`:

strawberry dev graphql-server

<img width="940" height="89" alt="image" src="https://github.com/user-attachments/assets/75e85d38-7156-4a40-8de9-57ba8a2502da" />
*Gambar 13: Server Strawberry GraphQL berjalan aktif pada http://0.0.0.0:8000/graphql.*

<img width="940" height="486" alt="image" src="https://github.com/user-attachments/assets/f08304b3-9d97-48a0-bd3a-ba21996c4ca0" />
*Gambar 14: Eksekusi query sdms { id npp nama } pada GraphiQL Explorer di browser menghasilkan data JSON seluruh karyawan.*

**Penjelasan Gambar 13 & 14:**
Pada antarmuka GraphiQL Explorer, penulisan *query* `sdms { id npp nama }` di panel kiri berhasil mengembalikan respons JSON berisi seluruh data dari tabel `sdm` di panel kanan.

---

#### B. gRPC Server (`~/src/grpc/server`)

Membuka terminal WSL baru, mendefinisikan kontrak Protocol Buffers pada `service.proto`, mengompilasinya menggunakan `grpc_tools.protoc`, lalu membuat dan menjalankan `server.py`:

cd ~/src/grpc/server
deactivate 2>/dev/null || true
source .venv/bin/activate

cat << 'EOF' > service.proto
syntax = "proto3";

package mydb;

message SdmRequest {
  int32 id = 1;
}

message SdmResponse {
  int32 id = 1;
  string npp = 2;
  string nama = 3;
}

service SdmService {
  rpc GetSdm (SdmRequest) returns (SdmResponse);
}
EOF

python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto
ls -la service_pb2*

<img width="695" height="660" alt="image" src="https://github.com/user-attachments/assets/4bc616b5-a656-48c0-b4ef-1010cc8d2f0b" />
*Gambar 15: Pembuatan file service.proto, kompilasi menjadi stub Python, dan awal penulisan server.py.*

<img width="695" height="612" alt="image" src="https://github.com/user-attachments/assets/c753a809-dd3a-4f50-976a-ac994d5a9940" />
*Gambar 16: Penyelesaian skrip server.py, verifikasi file service_pb2.py & service_pb2_grpc.py, serta aktivasi gRPC server di port 50051.*

**Penjelasan Gambar 15 & 16:**
Kompilator `protoc` menghasilkan dua berkas *stub* (`service_pb2.py` untuk struktur pesan dan `service_pb2_grpc.py` untuk kelas layanan). Skrip `server.py` mengimplementasikan method `GetSdm` dan mendengarkan permintaan RPC pada port `50051`.

---

#### C. gRPC Client (`~/src/grpc/client`)

Membuka tab terminal WSL baru, menyalin dan mengompilasi `service.proto` yang identik pada sisi klien, serta membuat dan menjalankan `client.py` untuk menguji pemanggilan RPC dengan `id=1` (data ditemukan) dan `id=10000` (data tidak ditemukan):

cd ~/src/grpc/client
deactivate 2>/dev/null || true
source .venv/bin/activate

cat << 'EOF' > service.proto
syntax = "proto3";

package mydb;

message SdmRequest {
  int32 id = 1;
}

message SdmResponse {
  int32 id = 1;
  string npp = 2;
  string nama = 3;
}

service SdmService {
  rpc GetSdm (SdmRequest) returns (SdmResponse);
}
EOF

python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto

cat << 'EOF' > client.py
import grpc
import service_pb2
import service_pb2_grpc


def run_client():
    with grpc.insecure_channel("localhost:50051") as channel:
        stub = service_pb2_grpc.SdmServiceStub(channel)

        request = service_pb2.SdmRequest(id=1)
        try:
            response = stub.GetSdm(request_not_found)
            print(f"Sdm Name: {response.nama}")
        except grpc.RpcError as e:
            print(f"Error: {e.code()} {e.details()}")


if __name__ == "__main__":
    run_client()
EOF

python client.py

<img width="735" height="901" alt="image" src="https://github.com/user-attachments/assets/de787899-0bbe-4b39-8264-5fe0c8d25f47" />
*Gambar 17: Kompilasi proto di sisi klien dan hasil eksekusi client.py yang menampilkan "Sdm Name: Karyawan 1" serta penanganan error StatusCode.NOT_FOUND.*

**Penjelasan Gambar 17:**
Klien gRPC terhubung ke `localhost:50051` melalui *insecure channel*. Permintaan pertama (`id=1`) berhasil mengambil data `"Karyawan 1"`, sedangkan permintaan kedua (`id=10000`) ditangani dengan baik melalui status kode gRPC `StatusCode.NOT_FOUND` (`User not found`).

---

## 4. Pengerjaan Tugas Modul (Studi Kasus `inventaris.db` / Tabel `barang`)

### Langkah 0: Siapkan `inventaris.db` di Folder Server

Menyalin berkas basis data `inventaris.db` dari Modul 8 ke kedua direktori *server* (`graphql/server` dan `grpc/server`):

cp ~/prak-dis-dec/modul-08/inventaris.db ~/src/graphql/server/inventaris.db
cp ~/prak-dis-dec/modul-08/inventaris.db ~/src/grpc/server/inventaris.db

<img width="940" height="101" alt="image" src="https://github.com/user-attachments/assets/22237ebd-f005-4d89-8716-b12260fbddf9" />
*Gambar 18: Penyalinan file database inventaris.db ke folder server GraphQL dan gRPC.*

**Penjelasan Gambar 18:**
Berkas `inventaris.db` yang berisi tabel `barang` (dengan tipe data `INT`, `CHAR`, `VARCHAR`, `BOOLEAN`, dan `FLOAT`) disalin ke direktori kerja masing-masing *server*.

---

### Langkah 1: Tugas GraphQL (Ambil Semua Data Barang)

#### 1A. GraphQL Server (`~/src/graphql/server/tugas-graphql-server.py`)
Membuat skrip `tugas-graphql-server.py` untuk mengekspos data tabel `barang` melalui skema Strawberry GraphQL dan menjalankannya:

cd ~/src/graphql/server
deactivate 2>/dev/null || true
source .venv/bin/activate

cat << 'EOF' > tugas-graphql-server.py
import typing
import strawberry
from sqlmodel import Field, Session, SQLModel, create_engine, select


class Barang(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    jumlah_stok: int
    kode_rak: str
    nama_barang: str
    tersedia: bool
    harga_satuan: float


@strawberry.type
class BarangType:
    id: int
    jumlah_stok: int
    kode_rak: str
    nama_barang: str
    tersedia: bool
    harga_satuan: float


engine = create_engine("sqlite:///inventaris.db")


def get_barangs() -> typing.List[BarangType]:
    with Session(engine) as session:
        statement = select(Barang)
        results = session.exec(statement).all()
        return [
            BarangType(
                id=row.id,
                jumlah_stok=row.jumlah_stok,
                kode_rak=row.kode_rak,
                nama_barang=row.nama_barang,
                tersedia=row.tersedia,
                harga_satuan=row.harga_satuan,
            )
            for row in results
        ]


@strawberry.type
class Query:
    barangs: typing.List[BarangType] = strawberry.field(resolver=get_barangs)


schema = strawberry.Schema(query=Query)
EOF

strawberry dev tugas-graphql-server

<img width="878" height="1001" alt="image" src="https://github.com/user-attachments/assets/902eb021-3faa-48b0-9637-f7588743daa9" />
*Gambar 19: Pembuatan skrip tugas-graphql-server.py dan menjalankan server Strawberry pada port 8000.*

**Penjelasan Gambar 19:**
Model `BarangType` mendefinisikan keenam atribut tabel `barang` ke dalam skema GraphQL dan mengonversi setiap baris hasil kueri SQLModel melalui *resolver* `get_barangs`.

#### 1B. GraphQL Client (`~/src/graphql/client/tugas-graphql-client.py`)
Membuat skrip klien asinkron menggunakan pustaka `gql` untuk mengirimkan *query* `getBarangs` dan menampilkan seluruh data inventaris barang:

cd ~/src/graphql/client
deactivate 2>/dev/null || true
source .venv/bin/activate

cat << 'EOF' > tugas-graphql-client.py
import asyncio
from gql import Client, gql
from gql.transport.aiohttp import AIOHTTPTransport

transport = AIOHTTPTransport(url="http://localhost:8000/graphql")
client = Client(transport=transport)

query = gql(
    """
    query getBarangs {
      barangs {
        id
        jumlahStok
        kodeRak
        namaBarang
        tersedia
        hargaSatuan
      }
    }
    """
)


async def main():
    async with client as session:
        result = await session.execute(query)
        print(result)


asyncio.run(main())
EOF

python tugas-graphql-client.py

<img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/7657266e-c5a0-4897-98a9-f90729823ccf" />
*Gambar 20: Hasil eksekusi tugas-graphql-client.py yang menampilkan kelima data barang dari database inventaris.db.*

**Penjelasan Gambar 20:**
Klien GraphQL berhasil terhubung ke `http://localhost:8000/graphql` dan mencetak kamus (*dictionary*) data berisi kelima item barang lengkap dengan seluruh atribut tipe datanya.

---

### Langkah 2: Tugas gRPC (Ambil Salah Satu Data Barang)

#### 2A. gRPC Server (`~/src/grpc/server`)
Memperbarui definisi `service.proto` dengan paket `inventaris` dan pesan `BarangResponse` yang mencakup tipe data `int32`, `string`, `bool`, dan `float`, mengompilasinya, lalu menjalankan server gRPC baru:

cd ~/src/grpc/server
cat << 'EOF' > service.proto
syntax = "proto3";

package inventaris;

message BarangRequest {
  int32 id = 1;
}

message BarangResponse {
  int32 id = 1;
  int32 jumlah_stok = 2;
  string kode_rak = 3;
  string nama_barang = 4;
  bool tersedia = 5;
  float harga_satuan = 6;
}

service BarangService {
  rpc GetBarang (BarangRequest) returns (BarangResponse);
}
EOF

python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto
ls -la service_pb2*

cat << 'EOF' > server.py
from concurrent import futures
import grpc
from sqlmodel import Field, Session, SQLModel, create_engine, select
import service_pb2
import service_pb2_grpc


class Barang(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    jumlah_stok: int
    kode_rak: str
    nama_barang: str
    tersedia: bool
    harga_satuan: float


engine = create_engine("sqlite:///inventaris.db")


class BarangServiceServicer(service_pb2_grpc.BarangServiceServicer):
    def GetBarang(self, request, context):
        with Session(engine) as session:
            statement = select(Barang).where(Barang.id == request.id)
            barang_result = session.exec(statement).first()
            if barang_result is None:
                context.set_code(grpc.StatusCode.NOT_FOUND)
                context.set_details("Barang not found")
                return service_pb2.BarangResponse()
            return service_pb2.BarangResponse(
                id=barang_result.id,
                jumlah_stok=barang_result.jumlah_stok,
                kode_rak=barang_result.kode_rak,
                nama_barang=barang_result.nama_barang,
                tersedia=barang_result.tersedia,
                harga_satuan=barang_result.harga_satuan,
            )


def serve():
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    service_pb2_grpc.add_BarangServiceServicer_to_server(
        BarangServiceServicer(), server
    )
    server.add_insecure_port("[::]:50051")
    print("Server Inventaris gRPC started. Listening on port 50051...")
    server.start()
    server.wait_for_termination()


if __name__ == "__main__":
    serve()
EOF

python server.py

<img width="940" height="765" alt="image" src="https://github.com/user-attachments/assets/72ce12fc-2125-4328-81f1-60b7b9fed964" />
*Gambar 21: Pembaruan service.proto dengan skema BarangResponse dan kompilasi ulang stub pada grpc/server.*

<img width="940" height="737" alt="image" src="https://github.com/user-attachments/assets/30e59ce3-5fb3-419f-93ab-ff949736a14a" />
*Gambar 22: Server Inventaris gRPC aktif mendengarkan permintaan pada port 50051.*

**Penjelasan Gambar 21 & 22:**
Skema `BarangResponse` memetakan seluruh tipe data dari database ke tipe data native Protocol Buffers (`int32`, `string`, `bool`, `float`) dan siap melayani pemanggilan prosedur `GetBarang`.

#### 2B. gRPC Client (`~/src/grpc/client`)
Memperbarui dan mengompilasi `service.proto` di direktori klien, lalu menjalankan `client.py` untuk mengambil data barang dengan `id=1`:

cd ~/src/grpc/client
deactivate 2>/dev/null || true
source .venv/bin/activate

cat << 'EOF' > service.proto
syntax = "proto3";

package inventaris;

message BarangRequest {
  int32 id = 1;
}

message BarangResponse {
  int32 id = 1;
  int32 jumlah_stok = 2;
  string kode_rak = 3;
  string nama_barang = 4;
  bool tersedia = 5;
  float harga_satuan = 6;
}

service BarangService {
  rpc GetBarang (BarangRequest) returns (BarangResponse);
}
EOF

python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto

cat << 'EOF' > client.py
import grpc
import service_pb2
import service_pb2_grpc


def run_client():
    with grpc.insecure_channel("localhost:50051") as channel:
        stub = service_pb2_grpc.BarangServiceStub(channel)
        request = service_pb2.BarangRequest(id=1)
        try:
            response = stub.GetBarang(request)
            print(
                f"ID: {response.id} | Kode Rak: {response.kode_rak} | "
                f"Nama: {response.nama_barang} | Stok: {response.jumlah_stok} | "
                f"Tersedia: {response.tersedia} | Harga: {response.harga_satuan}"
            )
        except grpc.RpcError as e:
            print(f"Error: {e.code()} {e.details()}")


if __name__ == "__main__":
    run_client()
EOF

python client.py

<img width="940" height="931" alt="image" src="https://github.com/user-attachments/assets/fc05428b-2071-4073-991a-0830d808f784" />
*Gambar 23: Hasil eksekusi client.py yang berhasil mengambil detail barang ID 1 (Kabel UTP Cat6) melalui gRPC.*

**Penjelasan Gambar 23:**
Klien gRPC berhasil memanggil prosedur jarak jauh `GetBarang(id=1)` dan mencetak seluruh rincian data barang (`ID: 1 | Kode Rak: A01-1 | Nama: Kabel UTP Cat6 | Stok: 25 | Tersedia: True | Harga: 12500.5`) dengan akurat.

---

## 5. Kesimpulan

1. **Isolasi Lingkungan Microservices**: Penggunaan `uv` dan lingkungan virtual terpisah pada direktori `server` dan `client` memastikan tidak terjadinya konflik dependensi antar komponen sistem terdistribusi[cite: 18, 19].
2. **Fleksibilitas Query pada GraphQL**: Dengan menggunakan **Strawberry GraphQL** dan klien `gql`, aplikasi dapat mengambil seluruh kumpulan data relasional dari SQLite dalam satu kali permintaan *query* terstruktur sesuai *field* yang dibutuhkan[cite: 20, 23, 24].
3. **Efisiensi Komunikasi Biner pada gRPC**: Melalui kontrak **Protocol Buffers** (`.proto`) yang dikompilasi menjadi *stub* Python, **gRPC** mampu melakukan pemanggilan prosedur jarak jauh (*RPC*) dengan validasi tipe data yang ketat serta penanganan kode status kesalahan standar (`StatusCode.NOT_FOUND`)[cite: 25, 27, 28, 30].
