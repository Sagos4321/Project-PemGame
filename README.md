# PUZZLE PLATFORMER: DINO ESCAPE: THE LAST CHECKPOINT

## Anggota Kelompok

| No | Nama | NIM |
|----|------|-----|
| 1 | I Made Priadika | F1D02410008 |
| 2 | M. Sagos | F1D02410070 |
| 3 | Muhammad Tegar Bijanta | F1D02410081 |

## Deskripsi Game

**DINO ESCAPE: THE LAST CHECKPOINT** adalah game *2D Local Co-op Puzzle Platformer* yang dibuat menggunakan **Unity `2022.3.62f3`**. Dua pemain bekerja sama mengendalikan **Triceratops** (Player 1) dan **Pterodactyl** (Player 2) untuk melewati rintangan, memecahkan teka-teki tombol dan gerbang, mengaktifkan checkpoint bersama, serta mencapai garis akhir di setiap level.

## Karakter & Kemampuan

- **Triceratops (Player 1 — Heavy)**
  - Mampu menyeruduk dan menghancurkan batu penghalang (`BreakableRock`).
  - Dapat menginjak tombol batu berat (`requiresHeavyDino`) untuk membuka gerbang atau jembatan bagi partner.
- **Pterodactyl (Player 2 — Flying)**
  - Mampu melakukan *double jump* dan melayang (*glide*) di udara.
  - Dapat memanfaatkan arus angin vertikal (`WindUpdraft`) untuk mencapai tebing tinggi dan mengaktifkan sakelar bagi Triceratops.

## Kontrol Permainan

| Karakter / Aksi | Tombol | Fungsi |
|-----------------|--------|--------|
| **P1 — Triceratops** | `A` / `D` | Bergerak kiri / kanan |
| | `W` | Lompat |
| | `S` | Seruduk / hancurkan batu |
| **P2 — Pterodactyl** | `J` / `L` atau `◄` / `►` | Bergerak kiri / kanan |
| | `I` atau `▲` | Lompat & *double jump* |
| | Tahan `I` / `▲` di udara | Melayang (*glide*) |
| **Umum** | `R` | Ulang level cepat |
| | `ESC` / `P` | Jeda (*pause*) |

## Daftar Level

1. **Level 1 — Triceratops**: Pengenalan gerak dasar, lompatan, menghancurkan batu, dan tombol berat.
2. **Level 2 — Pterodactyl**: Pengenalan *double jump*, *glide* di atas lava, arus angin, dan sakelar tebing.
3. **Level 3 — Co-op 1**: Dasar kerja sama dua pemain (hancurkan batu, tombol jembatan, tombol berat, dan checkpoint bersama).
4. **Level 4 — Co-op 2 (Menantang)**: Duri, *moving platform*, arus angin, dan teka-teki dua tombol akhir secara bersamaan.
5. **Level 5 — Co-op 3 (Sulit)**: Platform sempit serta mekanik menahan tombol agar partner bisa melintas.
6. **Level 6 — Co-op 4 (Sangat Sulit)**: Tema gunung berapi dengan arus angin beratap, lompatan presisi, dan gerbang ganda.
7. **Level 7 — Co-op 5 (Ekstrem)**: Level finale dengan jalur terpisah atas–bawah dan gerbang akhir yang membutuhkan 3 tombol wajib.


## Cara Menjalankan

### Versi Desktop Windows (Siap Main)
1. Buka folder hasil *build* game.
2. Pastikan seluruh file dan folder pendukung (`PemGame Project_Data`, `MonoBleedingEdge`, `UnityPlayer.dll`, dan lainnya) tetap berada dalam satu folder yang sama — jangan dipindahkan atau dihapus.
3. Klik dua kali file **`PemGame Project`** yang bertipe **`Application`** (`PemGame Project.exe`, berukuran ~651 KB) untuk mulai bermain.
