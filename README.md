# u32-i32-converter

Conversii **zero-cost** între `u32` și `i32` pentru a stoca **4 miliarde de valori** în PostgreSQL folosind doar **4 bytes** (INTEGER).

[![Crates.io](https://img.shields.io/crates/v/u32-i32-converter)](https://crates.io/crates/u32-i32-converter)
[![License](https://img.shields.io/crates/l/u32-i32-converter)](https://github.com/tau/u32-i32-converter)

---

## 🎯 Problema

PostgreSQL nu are tipuri unsigned. `INTEGER` este `i32` și stochează doar **~2 miliarde** de valori (0 la 2.147.483.647). 

Dar tu ai nevoie de **4 miliarde** (0 la 4.294.967.295) și vrei să folosești doar 4 bytes, nu 8 (`BIGINT`).

## ✅ Soluția

O conversie matematică simplă care shiftează domeniul:

| PostgreSQL (i32) | Rust (u32) |
|------------------|------------|
| -2.147.483.648   | 0 |
| 0 | 2.147.483.648 |
| 2.147.483.647 | 4.294.967.295 |

**Zero overhead la runtime:** o singură instrucțiune de adunare/scădere.

---

## 📦 Instalare

```toml
[dependencies]
u32-i32-converter = "0.1"

✨ Autor
Creat cu 🦀 de Iuri, cu asistență de la DeepSeek AI (pair programming, 2026).

Această bibliotecă a fost scrisă în timpul unei sesiuni live de programare,
ca răspuns la nevoia de a stoca 4 miliarde de ID-uri în PostgreSQL
fără a risipi 4 bytes per rând cu BIGINT.