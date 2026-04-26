# 🗂️ Queue — Visualisasi Studi Kasus Nyata

> **Struktur Data & Algoritma** · Implementasi Queue dalam Python dengan animasi interaktif untuk 5 studi kasus dunia nyata.

---

## 📖 Deskripsi

Repositori ini merupakan pelengkap materi **Queue (Antrian)** pada mata kuliah Struktur Data & Algoritma. Setiap studi kasus diimplementasikan sebagai modul Python yang menghasilkan **animasi GIF** step-by-step, sehingga konsep Queue menjadi lebih mudah dipahami secara visual.

Queue adalah struktur data linear yang mengikuti prinsip **FIFO (First In, First Out)** — elemen yang pertama masuk adalah yang pertama keluar.

---

## 📁 Struktur Repositori

```
queue-visualization/
├── case1_printer_queue.py       # Studi Kasus 1: Antrian Printer Bersama
├── case2_hot_potato.py          # Studi Kasus 2: Permainan Hot Potato
├── case3_hospital_queue.py      # Studi Kasus 3: Antrian Rumah Sakit (Priority Queue)
├── case4_bfs.py                 # Studi Kasus 4: BFS – Breadth-First Search
├── case5_airport_sim.py         # Studi Kasus 5: Simulasi Loket Tiket Bandara
├── outputs/
│   ├── case1_printer_queue.gif
│   ├── case2_hot_potato.gif
│   ├── case3_hospital_queue.gif
│   ├── case4_bfs.gif
│   └── case5_airport_sim.gif
└── README.md
```

---

## 🧰 Prasyarat & Instalasi

**Python** 3.8 atau lebih baru diperlukan.

```bash
# Clone repositori
git clone https://github.com/username/queue-visualization.git
cd queue-visualization

# Install dependensi
pip install matplotlib numpy
```

> Tidak ada dependensi eksternal lain — semua implementasi Queue ditulis murni dengan Python standar (`collections.deque` digunakan sebagai backend internal).

---

## 🚀 Cara Menjalankan

Setiap file dapat dijalankan secara independen:

```bash
python case1_printer_queue.py
python case2_hot_potato.py
python case3_hospital_queue.py
python case4_bfs.py
python case5_airport_sim.py
```

Setiap script akan menghasilkan file `.gif` di direktori `outputs/`.

---

## 📌 Studi Kasus

---

### Studi Kasus 1 — Antrian Printer Bersama

**File:** `case1_printer_queue.py`

**Konsep:** FIFO murni — dokumen dicetak sesuai urutan kedatangan.

**Skenario:**
Banyak pengguna mengirim dokumen ke satu printer bersama. Printer hanya dapat mencetak satu dokumen pada satu waktu. Dokumen yang dikirim lebih awal akan dicetak lebih dahulu.

**Operasi Queue:**
| Aksi | Operasi |
|------|---------|
| User kirim dokumen | `enqueue(doc)` |
| Printer mulai cetak | `dequeue()` |
| Cek antrian kosong | `isEmpty()` |

**Ilustrasi Alur:**
```
User 1 kirim: enqueue("laporan.pdf")  → Queue: [laporan.pdf]
User 2 kirim: enqueue("tugas.docx")   → Queue: [laporan.pdf, tugas.docx]
User 3 kirim: enqueue("foto.jpg")     → Queue: [laporan.pdf, tugas.docx, foto.jpg]

Printer: dequeue() → Mencetak "laporan.pdf"
Printer: dequeue() → Mencetak "tugas.docx"
Printer: dequeue() → Mencetak "foto.jpg"
```

**Kompleksitas:** enqueue O(1) · dequeue O(1)

---

### Studi Kasus 2 — Permainan Hot Potato

**File:** `case2_hot_potato.py`

**Konsep:** Simulasi lingkaran pemain menggunakan teknik rotasi Queue.

**Skenario:**
Pemain duduk melingkar dan mengoper benda ("kentang panas") sebanyak `N` kali. Pemain yang memegang benda setelah `N` operan akan tersingkir. Proses diulang hingga tersisa satu pemenang.

**Teknik Queue Kunci:**

```python
def hot_potato(names, num):
    q = Queue()
    for name in names:
        q.enqueue(name)

    while len(q) > 1:
        for _ in range(num):
            q.enqueue(q.dequeue())  # operan melingkar
        q.dequeue()                 # tersingkir!

    return q.dequeue()              # pemenang!
```

| Teknik | Efek |
|--------|------|
| `dequeue()` → `enqueue()` | Simulasi operan melingkar |
| `dequeue()` tanpa `enqueue()` | Pemain tersingkir |

**Parameter dapat diubah:**
```python
PLAYERS_INIT = ["Alice", "Bob", "Citra", "Dedi", "Eka", "Fajar"]
NUM_PASS     = 4   # jumlah operan per ronde
```

---

### Studi Kasus 3 — Antrian Rumah Sakit (Priority Queue)

**File:** `case3_hospital_queue.py`

**Konsep:** Bounded Priority Queue — pasien kritis dilayani lebih dahulu, FIFO berlaku untuk prioritas yang sama.

**Skenario:**
Pasien datang dengan tingkat urgensi yang berbeda-beda. Sistem harus memprioritaskan pasien kritis tanpa mengabaikan prinsip antrian yang adil.

**Level Prioritas:**
| Level | Kategori | Warna |
|-------|----------|-------|
| 0 | Kritis | 🔴 Merah |
| 1 | Darurat | 🟠 Oranye |
| 2 | Menengah | 🟡 Kuning |
| 3 | Ringan | 🟢 Hijau |

**Implementasi:**

```python
class BoundedPriorityQueue:
    def __init__(self, num_levels):
        self._queues = [deque() for _ in range(num_levels)]

    def enqueue(self, item, priority):
        self._queues[priority].append(item)

    def dequeue(self):
        for q in self._queues:   # mulai dari prioritas tertinggi (0)
            if q:
                return q.popleft()
```

**Contoh urutan layanan:**
```
Masuk: Budi(P3), Ani(P0), Citra(P2), Dedi(P0), Eka(P1)
Keluar: Ani → Dedi → Eka → Citra → Budi
        (Ani & Dedi sama-sama P0, tapi Ani datang duluan → FIFO)
```

---

### Studi Kasus 4 — BFS (Breadth-First Search)

**File:** `case4_bfs.py`

**Konsep:** Queue sebagai engine BFS — menjamin penelusuran graf level demi level.

**Skenario:**
Pencarian jalur terpendek pada graf tak berbobot dari node awal. Sifat FIFO Queue memastikan node yang lebih dekat (level rendah) selalu diproses sebelum node yang lebih jauh.

**Algoritma:**

```python
def bfs(graph, start):
    visited = set()
    queue   = Queue()

    queue.enqueue(start)
    visited.add(start)

    while not queue.isEmpty():
        node = queue.dequeue()
        print(node)  # proses node

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.enqueue(neighbor)
```

**Graf yang digunakan:**
```
        A          ← Level 0
       / \
      B   C        ← Level 1
    / \ / | \
   D  E F  G      ← Level 2
      |     |
      H     I     ← Level 3

Urutan BFS dari A: A → B → C → D → E → F → G → H → I
```

**Mengapa Queue?** FIFO memastikan node level 1 selesai diproses semua sebelum node level 2 diproses — inilah yang menjamin jalur terpendek.

---

### Studi Kasus 5 — Simulasi Loket Tiket Bandara

**File:** `case5_airport_sim.py`

**Konsep:** Discrete Event Simulation — memodelkan sistem antrian nyata untuk analisis kapasitas.

**Skenario:**
Penumpang tiba secara acak di loket tiket bandara. Simulasi mengukur rata-rata waktu tunggu berdasarkan jumlah agen, kecepatan layanan, dan frekuensi kedatangan.

**Tiga Aturan per Tick Waktu:**

```python
for curTime in range(numMinutes + 1):
    # R1: Penumpang tiba? → enqueue
    if random.random() < 1 / betweenTime:
        queue.enqueue((passenger_name, curTime))

    # R2: Agen bebas & ada antrian? → dequeue & layani
    for agent in agents:
        if agent.is_free(curTime) and not queue.isEmpty():
            name, arrive_time = queue.dequeue()
            agent.start_serving(name, curTime, serviceTime)

    # R3: Layanan selesai? → agen bebas
    for agent in agents:
        agent.finish(curTime)
```

**Parameter simulasi (dapat diubah):**
```python
NUM_MINUTES  = 30   # durasi simulasi
NUM_AGENTS   = 3    # jumlah loket agen
SERVICE_TIME = 4    # menit per penumpang
BETWEEN_TIME = 3    # selang kedatangan rata-rata (menit)
```

**Insight Penting:**
| Jumlah Agen | Avg. Waktu Tunggu |
|-------------|-------------------|
| 2 agen | ~475 menit |
| 3 agen | ~1.14 menit |

> Penambahan hanya **1 agen** dapat memotong waktu tunggu lebih dari **99%**. Ini membuktikan betapa pentingnya analisis kapasitas sistem antrian nyata.

---

## 🔬 Perbandingan Implementasi Queue

| Aspek | Linear Array | Circular Array | Single Linked List | Double Linked List |
|-------|:---:|:---:|:---:|:---:|
| `enqueue` | O(1) | O(1) | O(1) | O(1) |
| `dequeue` | O(n)* | O(1) | O(1) | O(1) |
| `peek` | O(1) | O(1) | O(1) | O(1) |
| Kapasitas | Tetap | Tetap | Dinamis | Dinamis |
| False Overflow | Ya | Tidak | Tidak | Tidak |
| Deque Support | Tidak | Tidak | Tidak Efisien | **Ya — O(1)** |
| Memori/node | Kontigu | Kontigu | data + 1 ptr | data + 2 ptr |

> *O(n) karena harus menggeser semua elemen setelah dequeue pada implementasi naif.

**Rekomendasi:**
- **SLL Queue** → kebutuhan umum (semua O(1), kapasitas dinamis)
- **Circular Array** → kapasitas kecil dan tetap, akses cepat
- **DLL Queue** → butuh operasi di kedua ujung (Deque)

---

## 🎓 Konsep Kunci Queue

```
MASUK (enqueue) →  [ 7 | 13 | 45 | 19 | 28 ]  → KELUAR (dequeue)
                     rear                front
```

| Operasi | Deskripsi | Kompleksitas |
|---------|-----------|:---:|
| `enqueue(item)` | Tambah elemen di belakang (rear) | O(1) |
| `dequeue()` | Hapus & kembalikan elemen terdepan (front) | O(1) |
| `peek()` | Lihat elemen terdepan tanpa menghapus | O(1) |
| `isEmpty()` | Cek apakah queue kosong | O(1) |
| `isFull()` | Cek apakah queue penuh (array) | O(1) |
| `len()` | Jumlah elemen dalam queue | O(1) |

---

## 📚 Referensi

- **Goodrich, M.T., Tamassia, R., Goldwasser, M.H.** — *Data Structures and Algorithms in Python*, Wiley
- **Cormen, T.H., et al.** — *Introduction to Algorithms (CLRS)*, MIT Press
- **Miller, B., Ranum, D.** — *Problem Solving with Algorithms and Data Structures using Python*, Franklin Beedle

---

## 📄 Lisensi

Kode ini dibuat untuk keperluan **edukasi** pada mata kuliah Struktur Data & Algoritma.
Bebas digunakan dan dimodifikasi untuk tujuan pembelajaran.

---

<div align="center">
  <strong>Struktur Data & Algoritma — Queue Visualization</strong><br/>
  Dibuat dengan Python · Matplotlib · Animasi GIF
</div>
