# Asisten Informasi Produk Smartphone dengan LangGraph

AI agent yang menjawab pertanyaan seputar smartphone (harga resmi, spesifikasi, rekomendasi, kurs, dan cicilan). Agent memutuskan sendiri kapan harus mencari di web, menghitung, atau menjawab langsung. Proyek ini dibuat sebagai tugas Bootcamp Data Science, lalu diuji sampai gagal untuk melihat batas kemampuannya.

## Fitur

* Pencarian informasi terkini lewat Tavily, lengkap dengan URL sumber
* Kalkulator aman untuk cicilan, selisih harga, dan sisa budget
* Konversi kurs real time lewat API
* Memory percakapan per thread (budget dan kebutuhan user tersimpan di state)
* Observability dengan LangSmith dan callback logger (token, latensi, langkah)

## Arsitektur

```
START → extract → planner → ada tool_calls? → ya → tools → kembali ke planner
                                            → tidak → END
```

| Node | Tugas |
|---|---|
| `extract` | Mengisi `produk`, `budget_idr`, dan `kebutuhan` ke state |
| `planner` | LLM memutuskan menjawab langsung atau meminta tool |
| `tools` | Menjalankan tool dan menyimpan cuplikan hasil pencarian |

Tool: `web_search` (Tavily), `calculator`, `convert_currency`.

## Teknologi

Python, LangGraph, LangChain, Groq (`openai/gpt-oss-120b`), Tavily, LangSmith.

## Cara menjalankan

1. Buka notebook di Google Colab atau Jupyter.
2. Siapkan API key:
   * `GROQ_API_KEY` dari https://console.groq.com/keys
   * `TAVILY_API_KEY` dari https://app.tavily.com
   * `LANGSMITH_API_KEY` dari https://smith.langchain.com (opsional, untuk Soal 4)
3. Jalankan cell dari atas ke bawah. Cell pertama memasang dependensi:

```bash
pip install langgraph langchain langchain-tavily langchain-groq
```

Catatan: free tier Groq dibatasi sekitar 3 request per menit pada konfigurasi notebook ini, jadi satu pertanyaan bisa memakan 1 sampai 2 menit.

## Hasil pengujian

Enam pertanyaan beragam diuji, termasuk pertanyaan lanjutan, konsep umum, dan produk yang tidak ada.

| Pertanyaan | Jalur agent | Hasil |
|---|---|---|
| Rekomendasi HP dengan budget | Empat pencarian beruntun | Sebagian |
| Selisih budget dan cicilan | Dua kali `calculator` | Lulus |
| Beda layar OLED dan LCD | Tanpa tool | Lulus |
| Kurs USD ke rupiah dan selisih | `convert_currency` lalu `calculator` | Lulus |
| Produk fiktif | Satu pencarian, lalu menolak jujur | Lulus |
| Harga Galaxy S25 dan cicilan | Dua pencarian lalu `calculator` | Sebagian |

Pertanyaan berloop terpanjang memakai 5.451 token dan sekitar 81 detik. Sekitar 97 persen waktunya adalah menunggu rate limiter.

## Temuan penting

1. **Klaim harga resmi lemah.** Agent menyebut harga dari situs pihak ketiga sebagai harga resmi, dan angkanya berbeda dari daftar resmi Samsung per Februari 2026.
2. **Pencarian tidak pernah kosong.** Produk fiktif tetap mendapat hasil yang mirip. LLM menolak dengan jujur, tetapi tool tidak menyaring hasilnya.
3. **Error format tool call.** LLM sempat mengisi argumen yang salah sehingga Groq menolak request. Sekarang ditangani dengan retry di node `planner`.
4. **Pengaman bisa salah.** Pemeriksaan sumber awal memberi false positive karena karakter kutipan `【 】` ikut terbaca sebagai bagian URL.

## Keterbatasan

* Kualitas jawaban bergantung pada hasil pencarian
* Perilaku LLM tidak deterministik
* Latensi tinggi di free tier
* Harga cepat berubah dan agent tidak membandingkan toko
* Evaluasi baru mencakup 6 pertanyaan dengan satu kali run

## Rencana perbaikan

* Batasi pencarian ke domain resmi dan media tepercaya
* Sisipkan tanggal hari ini ke prompt
* Filter hasil dengan skor relevansi Tavily
* Batasi jumlah pencarian per pertanyaan
* Validasi URL sumber lewat program sebelum jawaban dikirim
