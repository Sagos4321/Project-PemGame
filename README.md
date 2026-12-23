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

## Cara Menjalankan

### Versi Desktop Windows (Siap Main)
1. Buka folder hasil *build* game.
2. Pastikan seluruh file dan folder pendukung (`PemGame Project_Data`, `MonoBleedingEdge`, `UnityPlayer.dll`, dan lainnya) tetap berada dalam satu folder yang sama — jangan dipindahkan atau dihapus.
3. Klik dua kali file **`PemGame Project`** yang bertipe **`Application`** (`PemGame Project.exe`, berukuran ~651 KB) untuk mulai bermain.
