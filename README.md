# Кино театрын тасалбарын үнэ

**Tuguldur Natsagdorj · B232270009**
F.CSA313 · Лаборатори 16 · 2026 оны намар

## Ажиллуулсан орчин

```text
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment Temurin-17.0.21.1+2 (build 17.0.21.1+2)
OpenJDK 64-Bit Server VM Temurin-17.0.21.1+2 (build 17.0.21.1+2, mixed mode, sharing)
Apache Maven 3.9.9
Maven home: /usr/share/maven
Java version: 17.0.21.1, vendor: Eclipse Adoptium, runtime: /home/guestono/Documents/University/csa313/lab16/jdk17
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.12.121+deb13-amd64", arch: "amd64", family: "unix"
```

## Тестийн дизайн

[EP болон BVA хүснэгт](test-design.md) дахь 20 тохиолдлын гурав нь анхны тестүүдэд байсан. Үлдсэн 17 тохиолдлыг нэмж, нийт 25 тест ажиллуулав. [Анхны 8 тест](results/mvn-verify-start.txt) бүгд тэнцэж, [JaCoCo](results/jacoco-start.csv) 18 мөрөөс 18, 16 салаанаас 15-ыг хамарсан. [Эхний PIT хэмжилтээр](results/pit-start.txt) 31 мутантаас 23-ыг илрүүлсэн (74%).

## Илэрсэн алдаа

[Анхны кодын](https://github.com/B232270009/lab16-sqat/blob/369efe8964c3f4d1a9e1ac1fcc92336a2a76bfff/src/main/java/mn/edu/must/sqat/TicketPricing.java) гурван зөрүү [долоон тестийг унагасан](results/mvn-test-red.txt). Хүснэгтийн мөрийн дугаар нь засварын өмнөх кодод хамаарна.

| № | Мөр, илэрхийлэл | Javadoc дүрэм | Тест ба логийн хэсэг | Төрөл |
|---|---|---|---|---|
| 1 | 36 · `age <= 6` | 5 нас хүртэл үнэгүй. 6 наснаас 5000 ₮. | T04 · `basePriceAtBoundaries` · `expected: <5000> but was: <0>` | Дээд зааг |
| 2 | 42 · `age > 65` | 65 наснаас ахмадын үнэ 4000 ₮. | T08 · `basePriceAtBoundaries` · `expected: <4000> but was: <10000>` | Доод зааг |
| 3 | 55 · `price / 20` | Амралтын өдөр 20% нэмээд бүлгийн хөнгөлөлтийг тооцно. | T15–T17, T19–T20 · `finalPriceForDayAndGroup` · T15 дээр `expected: <12000> but was: <10500>` | Буруу хуваагч |

Гурав дахь алдаа нэг хүний тасалбарт 5% нэмсэн тул бүлгийн үнэд давхар нөлөөлсөн. T17-д 12 000 × 0.85 = 10 200 ₮ гарах ёстой байхад 10 500 × 0.85 = 8925 ₮ гарсан.
