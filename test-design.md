# Тасалбарын үнийн тестийн дизайн

[TicketPricing-ийн Javadoc](src/main/java/mn/edu/must/sqat/TicketPricing.java)-д заасан нэг тасалбарын үнийг төгрөгөөр тооцов. Амралтын өдөр суурь үнийг 120/100-аар үржүүлнэ. Дараа нь 10 ба түүнээс олон хүнтэй бол гарсан үнийг 85/100-аар үржүүлнэ. Жишээ нь 30 настай, амралтын өдөр 10 хүний бүлэгт багтсан хүний үнэ 10 000 × 120 / 100 × 85 / 100 = 10 200 ₮.

## 1. Эквивалент ангиуд (EP)

| ID | Оролт | Муж | Хүлээх үр дүн |
|---|---|---|---|
| E1 | age | < 0 | IllegalArgumentException |
| E2 | age | 0–5 | 0 |
| E3 | age | 6–17 | 5000 |
| E4 | age | 18–64 | 10000 |
| E5 | age | 65–120 | 4000 |
| E6 | age | > 120 | IllegalArgumentException |
| F1 | weekend | false | Суурь үнэ хэвээр |
| F2 | weekend | true | 20% нэмнэ |
| F3 | groupSize | < 1 | IllegalArgumentException |
| F4 | groupSize | 1–9 | Хөнгөлөлтгүй |
| F5 | groupSize | ≥ 10 | Тухайн өдрийн үнээс 15% хасна |

## 2. Заагийн утгууд (BVA)

| Зааг | Хоёр талд шалгах утга | Шилжилт |
|---|---|---|
| E1/E2 | −1, 0 | Хүчингүй → үнэгүй |
| E2/E3 | 5, 6 | Үнэгүй → хүүхэд |
| E3/E4 | 17, 18 | Хүүхэд → насанд хүрэгч |
| E4/E5 | 64, 65 | Насанд хүрэгч → ахмад |
| E5/E6 | 120, 121 | Ахмад → хүчингүй |
| F3/F4 | 0, 1 | Хүчингүй → нэг хүн |
| F4/F5 | 9, 10 | Хөнгөлөлт эхлэх босго |
| F1/F2 | false, true | Ижил нас, бүлэгтэй үед өдрийн нөлөөг ялгана |

## 3. JUnit тестийн төлөвлөгөө

Мөр бүр нэг дуудлагыг шалгана. T01, T11, T14-ийг эхний багцын negativeAgeThrows, zeroGroupThrows, groupDiscountWeekday тестүүд шалгадаг.

| ID | Дуудлага | Хүлээх үр дүн | EP/BVA |
|---|---|---|---|
| T01 | basePrice(-1) | IllegalArgumentException | E1 |
| T02 | basePrice(0) | 0 | E2 |
| T03 | basePrice(5) | 0 | E2 |
| T04 | basePrice(6) | 5000 | E3 |
| T05 | basePrice(17) | 5000 | E3 |
| T06 | basePrice(18) | 10000 | E4 |
| T07 | basePrice(64) | 10000 | E4 |
| T08 | basePrice(65) | 4000 | E5 |
| T09 | basePrice(120) | 4000 | E5 |
| T10 | basePrice(121) | IllegalArgumentException | E6 |
| T11 | finalPrice(30, false, 0) | IllegalArgumentException | E4 F1 F3 |
| T12 | finalPrice(30, false, 1) | 10000 | E4 F1 F4 |
| T13 | finalPrice(30, false, 9) | 10000 | E4 F1 F4 |
| T14 | finalPrice(30, false, 10) | 8500 | E4 F1 F5 |
| T15 | finalPrice(30, true, 1) | 12000 | E4 F2 F4 |
| T16 | finalPrice(30, true, 9) | 12000 | E4 F2 F4 |
| T17 | finalPrice(30, true, 10) | 10200 | E4 F2 F5 |
| T18 | finalPrice(5, true, 10) | 0 | E2 F2 F5 |
| T19 | finalPrice(12, true, 11) | 5100 | E3 F2 F5 |
| T20 | finalPrice(70, true, 10) | 4080 | E5 F2 F5 |
