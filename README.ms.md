# SenangWebs Quiz (SWQ)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

Pustaka JavaScript yang ringan dan fleksibel untuk membuat kuiz interaktif dengan pelbagai jenis soalan, mod maklum balas yang boleh dikonfigurasi, dan generasi UI terbina dalam.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![SenangWebs Quiz Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-quiz/master/swq_preview.png)

<a id="features"></a>
## ciri-ciri

- **Jenis Soalan Berbilang:** Pilihan (satu pilihan), pelbagai pilihan, true/false (atau `boolean`), input teks, dan input nombor
- **Tiga mod maklum balas:**
  - **Standard** - Tunjukkan semua maklum balas pada penyelesaian kuis, dengan tinjauan jawapan setiap soalan
  - **Segera** - Tunjukkan maklum balas selepas setiap soalan, kemudian teruskan dengan eksplisit **Berlanjut** langkah
  - **Retry** - Beri pengguna peluang untuk mencuba semula jawapan yang tidak betul sehingga mereka mendapatnya dengan betul
- **Built-in Timer:** Optional countdown timer dengan penghentian kuis automatik; pengajuan selepas tarikh akhir ditolak
- **N Kawalan navigasi:** Tetapan navigasi back/previous dan melompat soalan; draf yang tidak dihantar disimpan semasa menavigasi kembali
- **Aotomatik UI Generasi:** Mencipta antara muka soalan lengkap dari atribut data mudah
- **Fallback Controls:** Secara automatik menjana setiap kawalan yang hilang secara bebas (Next, Previous, Skip) jadi setiap konfigurasi mempunyai laluan penyelesaian
- **Flexible Integration:** Bekerja dengan struktur HTML sedia ada atau menghasilkan semuanya secara automatik
- **Modern Styling:** CSS bersih, responsif dengan kelas yang boleh disesuaikan
- **Pengesahan Jawapan Pintar:** Teks yang tidak sensitif terhadap kes dengan kedua-dua sisi dipotong, perbandingan numerik ketat, asli `true`/`false` jawapan, dan array jawapan untuk pelbagai pilih
- **Komplek Hasil:** Penilaian terperinci dengan pengiraan peratusan, pengesanan sebab penyelesaian, dan tinjauan jawapan akhir kuis
- **Quiz Lifecycle:** `reset()` untuk mengambil semula kuiz; `destroy()` memulihkan tanda asalnya supaya bekas boleh dimulakan semula
- **CSP Sesuai:** Tiada pengendali acara dalam talian - berfungsi di bawah Dasar Keselamatan Kandungan (catatan: data soalan diberikan sebagai teks biasa, yang juga mengelakkan pelanggaran Jenis Percaya)
- **Diakses dengan lalai:** Label dan semantik kumpulan untuk input yang dihasilkan, kawasan langsung untuk maklum balas dan hasil, dan fokus dipindahkan pada perubahan soalan

<a id="quick-start"></a>
## Permulaan Cepat

1. **Sertakan fail:**

```html
<!-- Unminified (development) -->
<link rel="stylesheet" href="dist/swq.css">
<script src="dist/swq.js"></script>

<!-- Minified (production) -->
<link rel="stylesheet" href="dist/swq.min.css">
<script src="dist/swq.min.js"></script>
```

2. **Membuat kuis minimum:**

```html
<div data-swq-quiz data-swq-feedback-mode="immediate">
    <div data-swq-question-id="q1">
        <p>What is 2 + 2?</p>
        <div data-swq-type="choice" data-swq-answer="4"
             data-swq-options='["2", "3", "4", "5"]'></div>
    </div>
</div>
```

Pustaka ini secara automatik memulakan semasa memuat halaman dan menghasilkan semua elemen UI yang diperlukan.

<a id="installation--build"></a>
## Pemasangan & Pembinaan

<a id="using-cdn-quickest-start"></a>
### Menggunakan CDN (Mulai Cepat)

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Quiz</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/senangwebs-quiz@1.0.3/dist/swq.min.css">
</head>
<body>
    <div data-swq-quiz data-swq-feedback-mode="immediate" data-swq-timer="120">
        <div data-swq-question-id="q1">
            <p>What is the capital of France?</p>
            <div data-swq-type="text" data-swq-answer="Paris"></div>
        </div>

        <div data-swq-question-id="q2">
            <p>Which planet is known as the Red Planet?</p>
            <div data-swq-type="choice"
                 data-swq-answer="Mars"
                 data-swq-options='["Earth", "Mars", "Jupiter", "Venus"]'></div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
</body>
</html>
```

Pin versi konkrit dalam halaman pengeluaran supaya halaman yang digunakan tidak pernah menerima
versi yang berbeza tanpa penerbitan permohonan.

**N CDN alternatif:**

```html
<!-- unpkg CDN -->
<link rel="stylesheet" href="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.css">
<script src="https://unpkg.com/senangwebs-quiz@1.0.3/dist/swq.min.js"></script>
```

<a id="local-build"></a>
### Bangunan tempatan

```bash
npm install
npm run build
npm test
```

Keluar semua empat fail ke `dist/`:
- `swq.js` / `swq.css` -- tidak terminimalkan dengan peta sumber (pembangunan)
- `swq.min.js` / `swq.min.css` -- berukuran kecil (penjanaan)

<a id="quiz-configuration"></a>
## Konfigurasi kuis

Mengkonfigurasi tingkah laku kuis menggunakan atribut data pada bekas utama:

| Atribut                | Nilai                           | Default    | Penerangan                         |
| ------------------------ | -------------------------------- | ---------- | ----------------------------------- |
| `data-swq-quiz`          | --                               | diperlukan   | Tanda bekas kuis            |
| `data-swq-feedback-mode` | `standard`, `immediate`, `retry` | `standard` | Bila untuk menunjukkan maklum balas               |
| `data-swq-allow-back`    | `true`, `false`                  | `false`    | Mengaktifkan navigasi soalan sebelumnya |
| `data-swq-allow-skip`    | `true`, `false`                  | `false`    | Perbolehkan untuk melewatkan soalan            |
| `data-swq-timer`         | nombor (selua)                 | `0`        | Tempoh masa kuiz (0 = tidak ada pemutar waktu)      |

```html
<div data-swq-quiz
     data-swq-feedback-mode="retry"
     data-swq-allow-back="true"
     data-swq-allow-skip="true"
     data-swq-timer="300">
    <!-- Questions here -->
</div>
```

<a id="question-types"></a>
## Jenis Soalan

<a id="1-multiple-choice-single-answer"></a>
### 1. Pilihan Berbilang (Jawapan Satu)

```html
<div data-swq-question-id="unique-id">
    <p>Which planet is closest to the Sun?</p>
    <div data-swq-type="choice"
         data-swq-answer="Mercury"
         data-swq-options='["Mercury", "Venus", "Earth", "Mars"]'></div>
</div>
```

<a id="2-multiple-select-multiple-answers"></a>
### 2. Pilihan Berbilang (Berbagai Jawapan)

Jawapan boleh dipisahkan koma atau susunan JSON:

```html
<div data-swq-question-id="colors">
    <p>Select all primary colors:</p>
    <div data-swq-type="select-multiple"
         data-swq-answer='["Red","Blue","Yellow"]'
         data-swq-options='["Red", "Green", "Blue", "Yellow", "Purple"]'></div>
</div>
```

### 3. True/False

Gunakan `true/false` atau alias `boolean`:

```html
<div data-swq-question-id="boolean">
    <p>JavaScript is a compiled language.</p>
    <div data-swq-type="true/false" data-swq-answer="False"></div>
</div>
```

<a id="4-text-input-case-insensitive"></a>
### 4. Masukan teks (tidak sensitif terhadap kes)

```html
<div data-swq-question-id="capital">
    <p>What is the capital of Japan?</p>
    <div data-swq-type="text" data-swq-answer="Tokyo"></div>
</div>
```

<a id="5-number-input"></a>
### 5. Masukan nombor

```html
<div data-swq-question-id="math">
    <p>What is 12 × 8?</p>
    <div data-swq-type="number" data-swq-answer="96"></div>
</div>
```

<a id="feedback-modes-explained"></a>
## Modus maklum balas dijelaskan

<a id="standard-mode-default"></a>
### Mod Standard (Default)

- Tiada maklum balas ditunjukkan semasa kuiz
- Semua hasil yang dipaparkan pada saat selesai, termasuk tinjauan jawapan setiap soalan (jawaban anda, jawapan yang betul, diabaikan)
- Soalan yang ditandai dengan correct/incorrect di akhir

<a id="drafts-and-submitted-answers"></a>
### Rancangan dan Jawapan yang Diletakkan

Jawapan yang diketik atau dipilih disimpan sebagai draf apabila anda menavigasi kembali, dan
berasingan daripada jawapan yang dikemukakan sehingga soalan dikemukakan. Seorang yang melompat
Rekod soalan tiada jawapan.

<a id="security-boundary"></a>
### Perbatasan Keselamatan

Ini adalah enjin kuis sisi pelanggan: jawapan yang betul dan skor keadaan
kelihatan dalam penyemak imbas. Itu baik untuk pembelajaran santai dan penilaian diri.
Jika keputusan menentukan sijil, pembayaran, akses, atau peperiksaan berwibawa
hasil, menghantar soalan, melaksanakan tarikh akhir, dan penilaian di pelayan;
mempercayai skor yang dilaporkan oleh pelanggan.

<a id="immediate-mode"></a>
### Mod segera

- maklum balas yang ditunjukkan selepas setiap jawapan yang dikemukakan
- Butang utama menjadi **Continue**; soalan seterusnya muncul hanya selepas dikliknya
- Input tidak berfungsi selepas menjawab

<a id="retry-mode"></a>
### Mod Percubaan Kembali

- Ulasan segera ditunjukkan
- Jawapan yang salah boleh dicuba lagi
- Harus mendapat jawapan yang betul untuk meneruskan

<a id="custom-ui-elements"></a>
## Elemen UI Sesuai

SWQ menghasilkan setiap kawalan yang hilang secara bebas, jadi mana-mana subset adat
kawalan mengekalkan laluan penyelesaian:

- Jika `Next` hilang, ia sentiasa dihasilkan.
- Jika `Previous` hilang dan `data-swq-allow-back` ditetapkan, ia dihasilkan.
- Jika `Skip` hilang dan `data-swq-allow-skip` ditetapkan, ia dihasilkan.
- Butang Periksa Jawab tersuai memeriksa jawapan semasa tanpa maju.

```html
<div data-swq-quiz>
    <!-- Custom timer display -->
    <div data-swq-timer class="my-timer">5:00</div>

    <!-- Questions here -->

    <!-- Custom controls -->
    <button type="button" data-swq-previous>Back</button>
    <button type="button" data-swq-check-answer>Submit</button>
    <button type="button" data-swq-skip-question>Skip</button>
    <button type="button" data-swq-next>Next</button>

    <!-- Custom results container (hidden by default via .swq-hidden) -->
    <div data-swq-results class="my-results"></div>
</div>
```

Kawalan yang dihasilkan menggunakan `type="button"`, jadi kuis boleh dimasukkan ke dalam
bentuk tanpa klik navigasi menghantar borang. Gunakan jenis yang sama untuk
kawalan kastam.

<a id="javascript-api"></a>
## API JavaScript

### Programmatic Initialization

```javascript
// Basic initialization (auto-finds [data-swq-quiz] elements)
// Returns array of newly created instances (elements already initialized are skipped)
var quizzes = SWQ.init('[data-swq-quiz]');

// With custom options; callbacks must be nested under settings
var quiz = SWQ.init('#my-quiz', {
    settings: {
        feedbackMode: 'immediate',
        allowBack: true,
        timer: 180,
        onStart: function() {
            console.log('Quiz started!');
        },
        onQuestionChange: function(question, index) {
            console.log('Question ' + (index + 1) + ': ' + question.text);
        },
        onComplete: function(results) {
            console.log('Score: ' + results.score + '/' + results.total + ' (' + results.percentage + '%)');
        }
    }
})[0];
```

<a id="programmatic-questions"></a>
### Soalan Program

```javascript
var quiz = SWQ.init('#container', {
    questions: [
        {
            id: 'q1',        // required, must be unique
            text: 'What is 2+2?', // required, rendered as plain text (no HTML)
            type: 'choice',  // choice | select-multiple | true/false | boolean | text | number
            answer: '4',
            options: ['2', '3', '4', '5']
        },
        {
            id: 'q2',
            text: 'Enter your name:',
            type: 'text',
            answer: 'Expected Answer'
        },
        {
            id: 'q3',
            text: 'Select all capitals:',
            type: 'select-multiple',
            answer: ['Paris', 'Tokyo'],   // arrays are preserved (commas inside options are safe)
            options: ['Paris', 'Tokyo', 'London']
        },
        {
            id: 'q4',
            text: 'The sky is blue.',
            type: 'boolean',
            answer: true                  // native booleans are accepted
        },
        {
            id: 'q5',
            text: 'How many?',
            type: 'number',
            answer: 0                     // zero is a valid answer
        }
    ]
})[0];
```

Soalan yang tidak sah ( hilang id/text/type/answer, jenis yang tidak diketahui, ID berganda)
tidak diarahkan dengan peringatan konsol; ujian tanpa soalan yang sah menunjukkan
mesej ralat daripada gagal.

<a id="instance-methods"></a>
### Kaedah Instansi

```javascript
// Access a quiz instance
var quiz = document.querySelector('#my-quiz').swq;

// Reset and retake the quiz
quiz.reset();

// Clean up: remove listeners, clear timer, and restore the original markup.
// The container can then be reinitialized with SWQ.init().
quiz.destroy();
```

<a id="event-callbacks"></a>
### Panggilan balik peristiwa

| Kembali panggilan           | Parameter          | Penerangan                  |
| ------------------ | ------------------- | ---------------------------- |
| `onStart`          | --                  | Dihubungi apabila kuis bermula      |
| `onQuestionChange` | `question`, `index` | Dihubungi apabila soalan berubah |
| `onComplete`       | `results`           | Dihubungi apabila kuis berakhir        |

Hasil struktur objek:

```javascript
{
    score: 8,           // Number of correct answers
    total: 10,          // Total questions
    percentage: 80,     // Score percentage
    reason: 'completed' // 'completed' or 'time_up'
}
```

<a id="styling--customization"></a>
## Gaya & Sesuai

<a id="key-css-classes"></a>
### Kelas CSS utama

| Kelas                    | Penerangan                        |
| ------------------------ | ---------------------------------- |
| `.swq-quiz-container`    | Kandungan pilihan untuk gaya jangkauan |
| `.swq-question`          | Kontainer soalan individu      |
| `.swq-question-text`     | Gaya teks soalan              |
| `.swq-options-container` | Kontainer untuk pilihan jawapan       |
| `.swq-option`            | Pilihan individu (radio/checkbox) |
| `.swq-input`             | Text/number medan input           |
| `.swq-feedback`          | Kawasan mesej maklum balas              |
| `.swq-correct`           | Terpakai untuk jawapan yang betul         |
| `.swq-incorrect`         | Terapan kepada jawapan yang salah       |
| `.swq-active`            | Soalan yang dilihat pada masa ini         |
| `.swq-hidden`            | Menyembunyikan elemen (`display: none`) |
| `.swq-controls-default`  | Kontainer butang lalai           |
| `.swq-results-default`   | Tampilan hasil lalai            |
| `.swq-result-summary`    | Kad ringkasan hasil               |

<a id="custom-styling-example"></a>
### Contoh gaya tersuai

```css
.swq-question {
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    padding: 24px;
    margin-bottom: 20px;
}

.swq-option:hover {
    background-color: #f7fafc;
    border-color: #4299e1;
}

.swq-correct {
    border-color: #48bb78;
    background-color: #f0fff4;
}

.swq-incorrect {
    border-color: #f56565;
    background-color: #fff5f5;
}
```

<a id="answer-validation-logic"></a>
## Jawap Logika Validasi

| Jenis            | Pengesahan                                              |
| --------------- | ------------------------------------------------------- |
| **pilihan**      | Perlawanan string yang tepat pada nilai yang dipilih                    |
| **true/false**  | Perlawanan yang tidak sensitif terhadap kes (`"True"`, `"true"`, `true`, `1` adalah setara) |
| **boolean**     | Alias untuk `true/false`; Boolean asli diterima        |
| **pilih-berbilang** | Perbandingan bebas susunan; jawapan boleh menjadi susunan JSON, susunan asli, atau comma-pisah; kedua-dua sisi dipotong |
| **teks**        | Pas yang tidak sensitif terhadap kes; ruang putih dipotong **kedua-duanya** jawapan yang dikemukakan dan dijangka |
| **number**      | Perbandingan numerik yang ketat (`"10"` = `"10.0"` = `10`; nilai yang cacat seperti `"10abc"` tidak pernah sesuai); `0` adalah jawapan yang sah |

Soalan yang tidak dijawab tidak boleh ditandai dengan betul.

<a id="examples"></a>
## Contoh

Periksa direktori `examples/` untuk pelaksanaan lengkap:

| Fail | Modus | Ciri-ciri yang Ditampilkan |
| ---- | ---- | ------------------ |
| `minimal.html` | Cuba lagi + Timer | Tetapan minimum, UI yang dihasilkan secara automatik |
| `custom-ui.html` | Cuba lagi | Semua jenis soalan, Tailwind CSS, butang tersuai |
| `timed-quiz.html` | Standard + Timer | Tekanan Countdown, skip dibenarkan, Malaysia trivia |
| `js-api.html` | Segera | API JavaScript penuh, panggilan balik acara, log acara langsung, `boolean` jenis, jawapan json array |
| `education-quiz.html` | Standard + Timer | Simulasi peperiksaan (tidak) back/skip), SPM Sejarah soalan |
| `food-culture.html` | Cuba lagi + Kembali + Salin | `reset()` &amp; amp; `destroy()` demo, `boolean` jenis, gaya khusus |

<a id="browser-support"></a>
## Sokongan penyemak imbas

| Penyemak imbas | Sokongan |
| ------- | ------- |
| Chrome / Edge | 2 versi utama terakhir |
| Firefox | 2 versi utama terakhir |
| Safari | 2 versi utama terakhir (macOS dan iOS) |

Paket ini tidak ditransklusi ke ES5; jika anda perlu menyokong penyemak imbas lama,
tambahkan saluran transpiliasi anda sendiri. Membina alat memerlukan Node.js 18 atau
lebih baru (lapangan `engines` dalam `package.json`).

Untuk pengguna TypeScript, deklarasi jenis dihantar ke `types/swq.d.ts`:

```typescript
import SWQ = require('senangwebs-quiz');

const quiz = SWQ.init('#my-quiz', {
    questions: [{ id: 'q1', text: '2 + 2?', type: 'choice', answer: '4', options: ['3', '4'] }],
    settings: { feedbackMode: 'immediate' }
})[0];
```

Pustaka hanya untuk penyemak imbas: mengimport entri npm dalam Node/SSR tanpa DOM
tidak akan menghidupkan semula secara automatik (referensi DOM dilindungi), tetapi `SWQ.init` memerlukan
`document` sebenar. Perlakukan penggunaan pelayar sebagai kontrak yang disokong.

<a id="license"></a>
## Lesen

Lisensi MIT - lihat fail Lisensi untuk butiran.

<a id="contributing"></a>
## Mempunyai sumbangan

Sumbangan dialu-alukan! Sila bebaskan untuk menghantar Permintaan Putar.
