# Zamanlayııcı

# CPU Süreç Zamanlayıcı Simülasyonu

Algoritma ve Programlama dersi grup ödevi. Tek çekirdekli bir CPU'nun zamanlayıcısını (scheduler) C dilinde simüle eden bir programdır. Program gerçek süreç çalıştırmaz; zamanı bir sayaçla ilerleterek her şeyi hesaplar.

Aynı süreç listesi sırayla üç algoritmayla çalıştırılır ve sonunda sonuçlar karşılaştırılır:

- **FCFS** (First Come First Served)
- **SJF** (Shortest Job First, kesintisiz)
- **Round Robin** (tur tabanlı, zaman dilimli)

## Grup Üyeleri

- Üye 1 — sorumlu olduğu bölüm
- Üye 2 — sorumlu olduğu bölüm
- Üye 3 — sorumlu olduğu bölüm

## Kısıtlar

- Yalnızca `stdio.h` kullanılır.
- `struct` ve `malloc/free` kullanılmaz.
- Veriler **paralel dizilerle** tutulur (`gelis[]`, `cpu[]`, `bitis[]`, `donus[]`, `bekleme[]`); `i` indeksi `P(i+1)` sürecine karşılık gelir.
- Global değişkenler yalnızca şunlardır: `gantt_surec[]`, `gantt_bas[]`, `gantt_bit[]`, `gantt_say`, `baglam_say`, `son_surec`.

## Derleme ve Çalıştırma

```bash
gcc -Wall -Wextra -o zamanlayici main.c
./zamanlayici < girdi.txt
```

(Dosya adını kendi kaynak dosyanıza göre değiştirin.)

## Girdi Biçimi

```
n zaman_dilimi
gelis_1 cpu_1
...
gelis_n cpu_n
```

Geçerli aralıklar: `1 ≤ n ≤ 20`, `zaman_dilimi ≥ 1`, her süreç için `gelis ≥ 0` ve `cpu ≥ 1`. Aksi durumda program hata mesajı yazıp `1` koduyla çıkar.

## Çıktı

Her algoritma için:

- **Gantt şeması:** bloklar `[P1 0-5]`, boşta blokları `[BOS 18-20]` biçiminde; satır başına en fazla 6 blok
- **Sonuç tablosu:** süreç numarası sırasıyla geliş, CPU, bitiş, dönüş ve bekleme değerleri
- **Özet:** ortalama bekleme, ortalama dönüş (virgülden sonra 2 basamak) ve bağlam değişimi sayısı

Sonunda üç algoritmanın ortalama bekleme süreleri yan yana yazılır ve en düşük olan belirtilir. Eşitlikte FCFS, SJF, Round Robin sırasıyla ilk olan seçilir.

## Örnek

Girdi:

```
5 3
0 5
1 3
2 8
3 2
20 4
```

Çıktının özeti:

| Algoritma | Ort. bekleme | Ort. dönüş | Bağlam değişimi |
|---|---|---|---|
| FCFS | 4.60 | 9.00 | 4 |
| SJF | **3.20** | 7.60 | 4 |
| Round Robin | 4.80 | 9.20 | 6 |

Gantt şemaları:

```
FCFS:        [P1 0-5] [P2 5-8] [P3 8-16] [P4 16-18] [BOS 18-20] [P5 20-24]
SJF:         [P1 0-5] [P4 5-7] [P2 7-10] [P3 10-18] [BOS 18-20] [P5 20-24]
Round Robin: [P1 0-3] [P2 3-6] [P3 6-9] [P4 9-11] [P1 11-13] [P3 13-16]
             [P3 16-18] [BOS 18-20] [P5 20-23] [P5 23-24]
```

En düşük ortalama bekleme süresi: **SJF**.

## Algoritma Kuralları

**FCFS:** Süreçler geliş zamanına göre sıralanır (eşitlikte numarası küçük olan önce). Kesintisiz, sonuna kadar çalışır.

**SJF:** CPU her boşaldığında gelmiş ve bitmemiş süreçlerden CPU süresi en kısa olan seçilir. Eşitlikte geliş zamanı erken olan, o da eşitse numarası küçük olan seçilir.

**Round Robin:** Süreçler P1…Pn sırasıyla dairesel dolaşılır. Sırası gelen süreç gelmiş ve bitmemişse en fazla zaman dilimi kadar çalışır, değilse atlanır. Bir turda hiçbir süreç çalışmadıysa boşta kuralı uygulanır ve yeni tur P1'den başlar.

**Ortak kurallar:**

- CPU boşta kalırsa saat, bitmemiş süreçlerin en erken geliş zamanına ilerletilir ve Gantt şemasına `BOS` bloğu eklenir.
- Bir süreç bloğu, kendinden önceki son süreç bloğundan farklı bir sürece aitse bağlam değişimi sayacı 1 artar. İlk süreç ve boşta blokları sayılmaz.
- Her algoritmadan önce global değişkenler ve sayaçlar sıfırlanır (`sistemSifirla`).

## Fonksiyonlar

| Fonksiyon | Görevi |
|---|---|
| `sistemSifirla` | Global sayaçları ve `bitis[]` dizisini sıfırlar |
| `blokEkle` | Gantt'a blok ekler, bağlam değişimini sayar |
| `enErkenGelis` | Bitmemiş süreçler arasında en erken geliş zamanını bulur |
| `fcfs`, `sjf`, `roundRobin` | Zamanlama algoritmaları |
| `sureleriHesapla` | Dönüş ve bekleme sürelerini hesaplar |
| `ortalamalar` | Ortalama dönüş ve bekleme süresini pointer parametrelerle verir |
| `baslikYaz` | Algoritma başlığını yazar (`static` sayaç kullanır) |
| `ganttYaz`, `tabloYaz` | Gantt şemasını ve sonuç tablosunu yazar |
| `raporla` | Bir algoritmanın tüm çıktısını üretir |
| `karsilastir` | Üç algoritmayı karşılaştırır |
| `main` | Girdiyi okur, üç algoritmayı sırayla çalıştırır |

## Bilinen Sınırlar

- En fazla 20 süreç desteklenir (`MAX_SUREC`).
- Gantt şeması en fazla 1000 blok tutar (`MAX_BLOK`). Round Robin'de çok küçük zaman dilimi ve çok uzun CPU süreleriyle bu sınır aşılabilir; `blokEkle` içinde sınır kontrolü yoktur.
- Round Robin, gerçek işletim sistemlerindeki bekleme kuyruğu yerine ödevde tanımlanan basitleştirilmiş dairesel taramayı kullanır.
