# Öğle Yemeği Seçici Program Oluştur

[freeCodeCamp](https://www.freecodecamp.org/) müfredatı kapsamında tamamlanmış başlangıç seviyesi bir JavaScript laboratuvar çalışmasıdır.

## 📌 Hakkında

Bu laboratuvarda bir dizide (array) tutulan öğle yemeği menüsünü yöneten bir program oluşturulmuştur. Menünün başına veya sonuna yemek eklenebilir, baştan veya sondan yemek çıkarılabilir, rastgele bir yemek seçilebilir ve menünün tamamı ekrana yazdırılabilir. Her fonksiyon menünün boş olduğu durumu da ele alır.

## 🧠 Çalışılan Kavramlar

- Dizi oluşturma ve fonksiyonlara parametre olarak gönderme
- Dizinin sonuna ve başına öğe eklemek için `push()` ve `unshift()`
- Dizinin sonundan ve başından öğe çıkarmak için `pop()` ve `shift()`
- Güncellenmiş diziyi fonksiyondan döndürme
- Rastgele indeks seçmek için `Math.random()` ve `Math.floor()`
- Diziyi okunabilir bir string'e çevirmek için `join()`
- Boş dizi durumunu ele almak için `if...else`
- `${}` ile template literal kullanımı

## 💻 Nasıl Çalıştırılır

1. Kodu tarayıcının geliştirici konsoluna yapıştır, veya
2. Node.js ile çalıştır:

```bash
node index.js
```

Dosya sadece fonksiyonları tanımlar. Denemek için en alta çağrılar ekleyebilirsin, örneğin:

```javascript
addLunchToEnd(lunches, "Tacos");
addLunchToStart(lunches, "Sushi");
showLunchMenu(lunches);
getRandomLunch(lunches);
removeLastLunch(lunches);
removeFirstLunch(lunches);
showLunchMenu(lunches);
```

## 📄 Örnek Çıktı

```
Tacos added to the end of the lunch menu.
Sushi added to the start of the lunch menu.
Menu items: Sushi, Tacos
Randomly selected lunch: [Sushi veya Tacos]
Tacos removed from the end of the lunch menu.
Sushi removed from the start of the lunch menu.
The menu is empty.
```

## 📄 Test Durumları

| Çağrı | Beklenen Sonuç |
|-------|----------------|
| `addLunchToEnd(lunches, "Tacos")` | `Tacos added to the end of the lunch menu.` yazdırır |
| `addLunchToEnd(["Pizza", "Tacos"], "Burger")` | `["Pizza", "Tacos", "Burger"]` döndürür |
| `addLunchToStart(["Burger", "Sushi"], "Pizza")` | `["Pizza", "Burger", "Sushi"]` döndürür |
| `removeLastLunch(["Stew", "Soup", "Toast"])` | `Toast removed from the end of the lunch menu.` yazdırır |
| `removeFirstLunch(["Salad", "Eggs", "Cheese"])` | `Salad removed from the start of the lunch menu.` yazdırır |
| `removeLastLunch([])` | `No lunches to remove.` yazdırır |
| `getRandomLunch([])` | `No lunches available.` yazdırır |
| `showLunchMenu(["Greens", "Corns", "Beans"])` | `Menu items: Greens, Corns, Beans` yazdırır |
| `showLunchMenu([])` | `The menu is empty.` yazdırır |

## 🔗 Lab Linki

[freeCodeCamp - Build a Lunch Picker Program](https://www.freecodecamp.org/learn/javascript-v9/#lab-lunch-picker-program)
