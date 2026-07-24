# TahsinAI - Aplikasi Evaluasi & Pembelajaran Tahsin Al-Qur'an Berbasis Machine Learning

Proyek ini merupakan Minimum Viable Product (MVP) startup **TahsinAI** untuk Mata Kuliah Kewirausahaan Syariah.

## 🔗 Tautan Artefak Proyek
* **Prototipe Figma:** [Klik di sini untuk melihat Prototipe Figma](https://www.figma.com/design/9DAn7lv810cJhf7cVo5diZ/TahsinAI?node-id=0-1&t=5sljSPcuiqIZPrtw-1)
* **Repository GitHub:** `https://github.com/Damara485/TahsinAI-MVP`

---

## 🛠️ Arsitektur Teknologi Machine Learning (Cutting-Edge)
Aplikasi TahsinAI memanfaatkan arsitektur *Hybrid Pipeline Machine Learning* untuk evaluasi bacaan Al-Qur'an secara real-time:

1. **Speech Recognition & Phoneme Alignment (Wav2Vec 2.0 / Whisper Fine-Tuned):**
   * Mengonversi sinyal audio bacaan pengguna menjadi deretan fonem (bunyi huruf) Al-Qur'an secara presisi sesuai standar *Rasm Utsmani*.
2. **Makhraj & Tajwid Error Classification (CNN + Transformer Classifier):**
   * Sinyal audio diproses menjadi *Mel-Spectrogram* untuk mendeteksi kesalahan spesifik seperti ketebalan bunyi (*Tafkhim/Tarqiq*), durasi harakat (*Mad*), dan sifat desis (*Safir*).
3. **Personalized Learning Recommendation Engine (XGBoost):**
   * Menganalisis riwayat kesalahan secara terintegrasi untuk memberikan rekomendasi materi latihan yang dipersonalisasi.
