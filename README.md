# Smart Contract Move - Kampus & Hello Sui

Proyek ini berisi contoh smart contract **Move** yang dijalankan di blockchain **Sui**.  
Terdapat dua module utama:
- hello_sui::hello_world – contoh dasar pembuatan objek greeting.
- kampus::data_mahasiswa_lengkap – simulasi sistem data mahasiswa.

---

1. Persiapan Lingkungan

Install Sui CLI
bash
choco install sui

2. Menyiapkan Struktur Project
.
├── Move.toml
└── sources
    ├── hello_world.move
    └── data_mahasiswa_lengkap.move

3. setting pada Move.toml
   [package]
    name = "kampus"
    version = "0.0.1"
    edition = "2024.beta"
    
    [addresses]
    kampus = "0x0"
    hello_sui = "0x0"
   
4. Melakukan Build/project
  sui move build

5. Melakukan Deploy smartcontract
6. sui client publish --gas-budget 100000000



