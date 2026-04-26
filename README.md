# Kamus Terminologi Quantum Computing

Kamus terminologi quantum computing yang mengonsolidasikan istilah-istilah kunci dalam ekosistem komputasi kuantum. Dirancang sebagai referensi komprehensif bagi siapapun yang ingin mendalami bidang ini dari sudut pandang IT, fisika, maupun disiplin ilmu yang lain.

Diurutin dari yang paling duluan muncul. Ini bukan exhaustive list, jadi ga semua hal ada di sini. Lumayan buat bahan biar catch up sama kondisi quantum computing sekarang.

---

## Tabel Pengelompokkan
Bisa diklik yg di istilah buat detil konteks-konteksnya

| Kategori | Istilah |
|----------|--------|
| konsep dasar | [Superposisi](#superposisi), [Quantum Tunneling](#quantum-tunneling), [EPR Paradox](#epr-paradox), [Entanglement](#entanglement), [No-Cloning Theorem](#no-cloning-theorem), [Qubit](#qubit), [NISQ](#nisq), [Quantum Advantage](#quantum-advantage) |
| algoritma | [Shor's Algorithm](#shors-algorithm), [Quantum Phase Estimation](#quantum-phase-estimation), [Grover's Algorithm](#grovers-algorithm), [Quantum Annealing](#quantum-annealing), [VQE](#vqe), [QAOA](#qaoa) |
| sirkuit & gate | [Quantum Circuit](#quantum-circuit), [Quantum Gate](#quantum-gate), [Hadamard Gate](#hadamard-gate), [Pauli-X Gate](#pauli-x-gate), [U Gate](#u-gate) |
| error correction | [QEC](#qec), [Logical Qubit](#logical-qubit), [Surface Code](#surface-code), [Stabilizer Formalism](#stabilizer-formalism) |
| komunikasi kuantum | [QKD](#qkd), [Quantum Teleportation](#quantum-teleportation), [Quantum Repeater](#quantum-repeater), [Quantum Internet](#quantum-internet) |
| kriptografi kuantum | [McEliece Cryptosystem](#mceliece-cryptosystem), [Post-Quantum Cryptography](#post-quantum-cryptography) |
| tools & platform | [Qudit](#qudit), [QUBO](#qubo), [QML](#qml), [Qiskit](#qiskit) |

---

### Superposisi
- <ins>Sejak</ins>: May '26
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: kondisi di mana qubit bisa berada di state 0 dan 1 sekaligus sebelum diukur. analogi populernya kucing Schrödinger yang hidup dan mati dalam satu waktu. ini yang bikin komputasi kuantum secara fundamental beda dari komputer biasa karena kita bisa proses banyak kemungkinan sekaligus
> Link: <https://en.wikipedia.org/wiki/Quantum_superposition>

### Quantum Tunneling
- <ins>Sejak</ins>: Jan '28
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: fenomena di mana partikel bisa menembus penghalang energi yang secara klasik harusnya ga bisa dilewatin. dimanfaatkan di Quantum Annealing untuk "loncat" dari solusi lokal menuju solusi global yang lebih optimal, sesuatu yang algoritma klasik sering nyangkut di sana
> Link: <https://en.wikipedia.org/wiki/Quantum_tunneling>

### EPR Paradox
- <ins>Sejak</ins>: Mar '35
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: paper Einstein-Podolsky-Rosen yang awalnya dimaksudkan untuk menyerang mekanika kuantum karena dianggap punya "spooky action at a distance" yang ga masuk akal. ironisnya malah jadi fondasi konsep entanglement yang sekarang jadi kunci quantum communication dan quantum teleportation
> Link: <https://en.wikipedia.org/wiki/EPR_paradox>

### Entanglement
- <ins>Sejak</ins>: Aug '35
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: kondisi di mana dua qubit saling terkait sedemikian rupa sehingga kita ga bisa ngitung state-nya secara terpisah. kalau qubit A diukur, state qubit B langsung ketahuan meski jaraknya jauh. ini fondasi dari quantum teleportation, QKD, dan quantum internet
> Link: <https://en.wikipedia.org/wiki/Quantum_entanglement>

### McEliece Cryptosystem
- <ins>Sejak</ins>: May '78
- <ins>Kategori</ins>: kriptografi kuantum
- <ins>Konteks</ins>: sistem enkripsi asimetris yang keamanannya berbasis pada sulitnya decode kode koreksi error acak. beda dari RSA, sistem ini terbukti tahan terhadap algoritma Shor sehingga jadi kandidat kuat untuk era post-quantum. trade-off-nya: ukuran kunci jauh lebih besar dari RSA
> Link: <https://en.wikipedia.org/wiki/McEliece_cryptosystem>

### No-Cloning Theorem
- <ins>Sejak</ins>: Oct '82
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: teorema yang bilang kita ga bisa bikin salinan sempurna dari quantum state yang belum diketahui. sirkuit kuantum jadi ga bisa "bercabang" kayak kabel listrik biasa. ini juga yang bikin error correction di quantum lebih susah dari klasik karena ga bisa sekadar copy data buat backup
> Link: <https://en.wikipedia.org/wiki/No-cloning_theorem>

### QKD
- <ins>Sejak</ins>: Jul '84
- <ins>Kategori</ins>: komunikasi kuantum
- <ins>Konteks</ins>: singkatan dari Quantum Key Distribution, cara distribusi kunci enkripsi yang secara fisika terbukti aman. kalau ada yang nyoba sadap, state qubit berubah dan ketahuanlah. sudah ada implementasi komersial, tapi jangkauannya masih terbatas karena butuh Quantum Repeater untuk jarak jauh
> Link: <https://en.wikipedia.org/wiki/Quantum_key_distribution>

### Quantum Circuit
- <ins>Sejak</ins>: Sep '89
- <ins>Kategori</ins>: sirkuit & gate
- <ins>Konteks</ins>: model komputasi kuantum yang paling umum dipakai, analoginya kayak rangkaian logika di komputer klasik. urutan gate diterapkan pada qubit dari kiri ke kanan. kalau mau belajar quantum computing dari perspektif IT, di sini titik mulainya: bikin dan baca quantum circuit
> Link: <https://en.wikipedia.org/wiki/Quantum_circuit>

### Quantum Gate
- <ins>Sejak</ins>: Sep '89
- <ins>Kategori</ins>: sirkuit & gate
- <ins>Konteks</ins>: operasi yang diterapkan ke qubit dalam circuit, representasinya adalah perkalian matriks. beda dari logic gate klasik, quantum gate harus bersifat unitary alias reversible. tiap gate untuk 1 qubit punya matriks 2x2, untuk 2 qubit matriks 4x4, dan seterusnya secara eksponensial
> Link: <https://en.wikipedia.org/wiki/Quantum_logic_gate>

### Hadamard Gate
- <ins>Sejak</ins>: Sep '89
- <ins>Kategori</ins>: sirkuit & gate
- <ins>Konteks</ins>: gate paling ikonik di quantum computing. fungsinya bikin superposisi dari state |0> menjadi kombinasi setara |0> dan |1>. nyaris selalu muncul di awal circuit karena hampir semua algoritma kuantum mulai dari state superposisi sebelum diolah lebih lanjut
> Link: <https://en.wikipedia.org/wiki/Hadamard_transform>

### Pauli-X Gate
- <ins>Sejak</ins>: Sep '89
- <ins>Kategori</ins>: sirkuit & gate
- <ins>Konteks</ins>: padanannya NOT gate di komputasi klasik, membalik state qubit dari |0> ke |1> dan sebaliknya. sering jadi titik awal belajar quantum gate karena paling gampang dipahami. matriksnya juga straightforward jadi bagus buat latihan perkalian matriks pertama di konteks quantum
> Link: <https://en.wikipedia.org/wiki/Quantum_logic_gate#Pauli-X_gate>

### Quantum Teleportation
- <ins>Sejak</ins>: Mar '93
- <ins>Kategori</ins>: komunikasi kuantum
- <ins>Konteks</ins>: protokol untuk mindahin quantum state dari satu lokasi ke lokasi lain menggunakan entanglement dan classical communication. bukan teleportasi materi, informasinya yang berpindah. tetap butuh kirim 2 classical bit lewat saluran biasa jadi ga melanggar relativitas. sudah didemonstrasikan di lab dan jadi fondasi riset quantum communication
> Link: <https://arxiv.org/abs/quant-ph/9305002>

### Shor's Algorithm
- <ins>Sejak</ins>: Nov '94
- <ins>Kategori</ins>: algoritma
- <ins>Konteks</ins>: algoritma kuantum yang bisa faktorisasi bilangan besar secara eksponensial lebih cepat dari komputer klasik. sering disebut sebagai "ancaman terbesar" buat kriptografi RSA karena kalau hardware kuantum udah kuat, enkripsi RSA bisa dibobol. sekarang masih butuh jutaan qubit buat ancam RSA 2048-bit
> Link: <https://arxiv.org/abs/quant-ph/9508027>

### Quantum Phase Estimation
- <ins>Sejak</ins>: Jan '95
- <ins>Kategori</ins>: algoritma
- <ins>Konteks</ins>: subroutine penting yang dipakai dalam banyak algoritma kuantum lain termasuk Shor's Algorithm. kegunaannya untuk estimasi eigenvalue dari operator kuantum, yang relevan banget di simulasi kimia dan material science. salah satu building block yang harus dipahami sebelum ngulik algoritma quantum yang lebih kompleks
> Link: <https://en.wikipedia.org/wiki/Quantum_phase_estimation_algorithm>

### QEC
- <ins>Sejak</ins>: Oct '95
- <ins>Kategori</ins>: error correction
- <ins>Konteks</ins>: singkatan dari Quantum Error Correction, teknik untuk lindungi informasi kuantum dari noise dan decoherence. lebih susah dari error correction klasik karena qubit ga bisa disalin (No-Cloning Theorem) dan pengukuran langsung merusak superposisi. solusinya pake qubit ancilla dan syndrome measurement supaya bisa deteksi error tanpa ganggu datanya
> Link: <https://en.wikipedia.org/wiki/Quantum_error_correction>

### Logical Qubit
- <ins>Sejak</ins>: Oct '95
- <ins>Kategori</ins>: error correction
- <ins>Konteks</ins>: qubit yang sudah dilindungi error correction, dibangun dari banyak physical qubit. analoginya: physical qubit itu transistor yang rentan noise, logical qubit itu circuit yang sudah reliable. buat jalanin algoritma kuantum yang berguna secara praktis, kita butuh logical qubit karena physical qubit sendirian terlalu rentan error
> Link: <https://en.wikipedia.org/wiki/Logical_qubit>

### Grover's Algorithm
- <ins>Sejak</ins>: Jul '96
- <ins>Kategori</ins>: algoritma
- <ins>Konteks</ins>: algoritma kuantum untuk pencarian di database yang tidak terstruktur. komputer klasik butuh O(N) untuk cari satu data dari N entri, Grover cuma butuh O(sqrt(N)). speedup-nya "cuma" quadratic tapi ini proven dan berlaku universal untuk semua jenis database tak terstruktur, bukan cuma kasus spesifik
> Link: <https://arxiv.org/abs/quant-ph/9605043>

### Surface Code
- <ins>Sejak</ins>: Jan '97
- <ins>Kategori</ins>: error correction
- <ins>Konteks</ins>: salah satu skema error correction yang paling banyak diriset dan dianggap paling menjanjikan untuk fault-tolerant quantum computing. qubit disusun dalam kisi 2D dan error dideteksi cukup dengan ngecek tetangga terdekat. keunggulannya: error threshold yang tinggi dan interaksi lokal aja jadi lebih feasible di hardware nyata
> Link: <https://en.wikipedia.org/wiki/Surface_code>

### Stabilizer Formalism
- <ins>Sejak</ins>: Sep '97
- <ins>Kategori</ins>: error correction
- <ins>Konteks</ins>: framework matematis untuk deskripsikan dan simulasikan error correction di sistem kuantum. pake operator Pauli untuk "stabilize" state yang diinginkan tanpa langsung mengukurnya. banyak kode QEC populer kayak Surface Code dan Shor Code dibangun di atas framework ini
> Link: <https://en.wikipedia.org/wiki/Stabilizer_code>

### Quantum Annealing
- <ins>Sejak</ins>: May '98
- <ins>Kategori</ins>: algoritma
- <ins>Konteks</ins>: pendekatan optimasi kuantum yang berbasis fisika bukan circuit. manfaatkan Quantum Tunneling untuk "loncat" dari local minimum ke global minimum, sesuatu yang algoritma klasik sering nyangkut di sana. hardware-nya punya arsitektur sendiri seperti D-Wave yang beda dari quantum circuit biasa. cocok untuk problem kombinatorial skala besar
> Link: <https://en.wikipedia.org/wiki/Quantum_annealing>

### Qudit
- <ins>Sejak</ins>: Sep '98
- <ins>Kategori</ins>: tools & platform
- <ins>Konteks</ins>: generalisasi qubit ke sistem d-level, contoh paling umum adalah qutrit (3-level). alih-alih cuma bisa |0> dan |1>, qudit bisa |0>, |1>, |2>, dst. menawarkan kepadatan informasi lebih tinggi per partikel tapi error correction-nya lebih kompleks. aktif diriset terutama buat aplikasi quantum communication
> Link: <https://en.wikipedia.org/wiki/Qudit>

### Quantum Repeater
- <ins>Sejak</ins>: Dec '98
- <ins>Kategori</ins>: komunikasi kuantum
- <ins>Konteks</ins>: perangkat yang dibutuhkan untuk bangun jaringan quantum jarak jauh. masalahnya qubit ga bisa dikuatkan kayak sinyal klasik karena No-Cloning Theorem, jadi solusinya pake entanglement swapping. sekarang jadi bottleneck utama menuju Quantum Internet karena masih dalam tahap riset intensif
> Link: <https://en.wikipedia.org/wiki/Quantum_repeater>

### Post-Quantum Cryptography
- <ins>Sejak</ins>: Mar '06
- <ins>Kategori</ins>: kriptografi kuantum
- <ins>Konteks</ins>: bidang kriptografi yang fokus bikin algoritma enkripsi yang aman bahkan ketika quantum computer udah kuat. bukan kriptografi yang pake quantum (itu QKD), tapi kriptografi klasik yang tahan serangan quantum seperti Shor's Algorithm. NIST sudah standardisasi beberapa algoritma PQC di 2024
> Link: <https://en.wikipedia.org/wiki/Post-quantum_cryptography>

### Quantum Internet
- <ins>Sejak</ins>: Sep '08
- <ins>Kategori</ins>: komunikasi kuantum
- <ins>Konteks</ins>: visi jaringan global yang bisa transmit qubit antar node menggunakan entanglement dan quantum teleportation. bukan pengganti internet biasa, tapi layer tambahan untuk komunikasi ultra-aman (QKD jarak jauh) dan distribusi komputasi kuantum. masih jauh dari kenyataan tapi sudah ada roadmap penelitiannya di berbagai negara
> Link: <https://en.wikipedia.org/wiki/Quantum_internet>

### QUBO
- <ins>Sejak</ins>: Jan '11
- <ins>Kategori</ins>: tools & platform
- <ins>Konteks</ins>: singkatan dari Quadratic Unconstrained Binary Optimization, format standar untuk encode optimization problem supaya bisa di-solve algoritma quantum kayak QAOA atau Quantum Annealing. semua constraint problem seperti TSP, knapsack, dan scheduling bisa ditranslate ke QUBO dengan matriks Q yang tepat. kalau mau pake quantum untuk optimization, ini langkah pertamanya
> Link: <https://en.wikipedia.org/wiki/Quadratic_unconstrained_binary_optimization>

### QML
- <ins>Sejak</ins>: Jul '14
- <ins>Kategori</ins>: tools & platform
- <ins>Konteks</ins>: singkatan dari Quantum Machine Learning, irisan antara machine learning dan quantum computing. ideanya pake quantum untuk speedup training atau representasi data ML. masih banyak yang debat apakah ada quantum advantage beneran di sini karena benchmark classical ML yang juga terus berkembang, tapi tetap jadi area riset yang aktif
> Link: <https://en.wikipedia.org/wiki/Quantum_machine_learning>

### VQE
- <ins>Sejak</ins>: Sep '14
- <ins>Kategori</ins>: algoritma
- <ins>Konteks</ins>: singkatan dari Variational Quantum Eigensolver, framework hybrid yang gabungin komputer kuantum dan klasik. komputer kuantum prepare state dan ukur energi, komputer klasik optimasi parameternya sampai konvergen ke ground state. cocok banget buat simulasi molekul dan material di era NISQ karena ga butuh circuit yang terlalu dalam
> Link: <https://arxiv.org/abs/1304.3061>

### QAOA
- <ins>Sejak</ins>: Nov '14
- <ins>Kategori</ins>: algoritma
- <ins>Konteks</ins>: singkatan dari Quantum Approximate Optimization Algorithm, algoritma kuantum untuk solve optimization problem dalam format QUBO. cara kerjanya: encode QUBO ke quantum circuit dengan dua layer bergantian (cost layer dan mixer layer), jalankan berulang kali, optimizer klasik cari parameter terbaik. masih aktif diriset apakah bisa ngalahin benchmark algoritma klasik
> Link: <https://arxiv.org/abs/1411.4028>

### U Gate
- <ins>Sejak</ins>: Mar '17
- <ins>Kategori</ins>: sirkuit & gate
- <ins>Konteks</ins>: gate universal yang bisa merepresentasikan semua single-qubit gate lain lewat tiga parameter (theta, phi, lambda). dipakai di Qiskit sebagai abstraksi umum. kalau mau bikin state qubit apapun dari |0>, apply U Gate dengan parameter yang tepat. berguna banget waktu mau design circuit kustom dari nol
> Link: <https://docs.quantum.ibm.com/api/qiskit/qiskit.circuit.library.UGate>

### Qiskit
- <ins>Sejak</ins>: Mar '17
- <ins>Kategori</ins>: tools & platform
- <ins>Konteks</ins>: framework Python dari IBM untuk nulis, simulasi, dan jalanin quantum circuit di hardware asli. ini yang paling banyak dipakai di komunitas quantum computing global. bisa akses IBM Quantum real hardware lewat cloud secara gratis. kalau mau mulai hands-on quantum computing, mulai dari sini
> Link: <https://www.ibm.com/quantum/qiskit>

### Qubit
- <ins>Sejak</ins>: Jun '95
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: unit informasi kuantum, padanannya bit di komputer klasik. bedanya bit cuma bisa 0 atau 1, qubit bisa superposisi dari keduanya. secara fisik bisa diimplementasi pake foton, ion terperangkap, atau superkonduktor. jumlah qubit yang stabil jadi salah satu metrik utama buat ukur kemampuan hardware quantum
> Link: <https://en.wikipedia.org/wiki/Qubit>

### NISQ
- <ins>Sejak</ins>: Jan '18
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: singkatan dari Noisy Intermediate-Scale Quantum, istilah buat era sekarang di mana kita udah punya quantum computer asli tapi qubit-nya masih rentan noise dan jumlahnya belum banyak. sebagian besar riset algoritma quantum sekarang dikondisikan dan dioptimasi untuk bisa jalan di era NISQ ini
> Link: <https://arxiv.org/abs/1801.00862>

### Quantum Advantage
- <ins>Sejak</ins>: Oct '19
- <ins>Kategori</ins>: konsep dasar
- <ins>Konteks</ins>: momen ketika quantum computer beneran lebih cepat dari komputer klasik terbaik untuk suatu task tertentu. Google klaim ini di 2019 dengan eksperimen Sycamore, tapi komunitas masih debat validitasnya. jadi benchmark penting buat nentuin kapan dan di problem apa quantum computing beneran berguna secara praktis
> Link: <https://en.wikipedia.org/wiki/Quantum_supremacy>

---
> Tau istilah lain yang harusnya masuk? Open a PR atau issue!
