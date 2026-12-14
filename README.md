# fake-ff-v2

![npm version](https://img.shields.io/npm/v/fake-ff-v2)
![npm downloads](https://img.shields.io/npm/dm/fake-ff-v2)
![license](https://img.shields.io/npm/l/fake-ff-v2)

Fake Free Fire lobby card generator — support bot WA, Telegram, website, dan lainnya.

## Preview

<img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/preview.jpg" width="250"/>

## Installation

```bash
npm install fake-ff-v2
```

## Usage

```javascript
const generateFF = require('fake-ff-v2')
const { generateDuo, generateSquad, generateSquad4, generateSquad5 } = require('fake-ff-v2')

// 1. Solo: custom username & lobby (1-30, kosong = random)
const solo = await generateFF({
  username: 'Ditzzx',
  lobby: 5
})

// 2. Duo (2 orang, lobby 1-50)
const duo = await generateDuo({
  usernames: ['JMK FUAD', 'JMK AMBA'],
  lobby: 1
})

// 3. Squad (auto-deteksi 4 atau 5 slot dari jumlah usernames)
const autoSquad = await generateSquad({
  usernames: ['JMK FUAD', 'JMK AMBA', 'JMK GATOT', 'JMK RUSDI']
})

// 4. Squad 4 orang (lobby 1-17)
const squad4 = await generateSquad4({
  usernames: ['Player1', 'Player2', 'Player3', 'Player4'],
  lobby: 11
})

// 5. Squad 5 orang (lobby 1-24), kosongkan slot dengan '' atau null
const squad5 = await generateSquad5({
  usernames: ['Player1', 'Player2', 'Leader', '', 'Player5'],
  lobby: 1,
  outputDir: './output'
})

console.log(solo)
// {
//   status: 'success',
//   code: 200,
//   username: 'Ditzzx',
//   lobby: 5,
//   result: './fake-ff/Ditzzx.jpg'
// }

console.log(squad4)
// {
//   status: 'success',
//   code: 200,
//   mode: 'squad4',
//   usernames: ['Player1', 'Player2', 'Player3', 'Player4'],
//   lobby: 11,
//   result: './fake-ff/Player1-squad4.jpg'
// }
```

## Parameters

| Parameter    | Type     | Required | Default | Description |
|--------------|----------|----------|---------|-------------|
| `username`   | string   | No       | Player  | Nama player solo (max 20 karakter) |
| `usernames`  | string[] | No       | -       | List nama player (2 untuk `duo`, 4 untuk `squad4`, 5 untuk `squad5`) |
| `mode`       | string   | No       | auto    | `'solo'`, `'duo'`, `'squad4'`, `'squad5'`, atau `'squad'` (auto). Kirim 2 nama tanpa mode → otomatis `duo` |
| `lobby`      | number   | No       | random  | Nomor lobby (`solo`: 1-30, `duo`: 1-50, `squad4`: 1-17, `squad5`: 1-24) |
| `outputDir`  | string   | No       | ./      | Folder output file JPG |

## Available Lobbies

### Solo (1–30)

| Lobby | Preview |
|-------|---------|
| 1 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/1.jpg" width="150"/> |
| 2 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/2.jpg" width="150"/> |
| 3 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/3.jpg" width="150"/> |
| 4 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/4.jpg" width="150"/> |
| 5 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/5.jpg" width="150"/> |
| 6 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/6.jpg" width="150"/> |
| 7 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/7.jpg" width="150"/> |
| 8 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/8.jpg" width="150"/> |
| 9 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/9.jpg" width="150"/> |
| 10 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/10.jpg" width="150"/> |
| 11 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/11.jpg" width="150"/> |
| 12 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/12.jpg" width="150"/> |
| 13 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/13.jpg" width="150"/> |
| 14 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/14.jpg" width="150"/> |
| 15 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/15.jpg" width="150"/> |
| 16 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/16.jpg" width="150"/> |
| 17 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/17.jpg" width="150"/> |
| 18 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/18.jpg" width="150"/> |
| 19 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/19.jpg" width="150"/> |
| 20 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/20.jpg" width="150"/> |
| 21 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/21.jpg" width="150"/> |
| 22 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/22.jpg" width="150"/> |
| 23 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/23.jpg" width="150"/> |
| 24 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/24.jpg" width="150"/> |
| 25 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/25.jpg" width="150"/> |
| 26 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/26.jpg" width="150"/> |
| 27 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/27.jpg" width="150"/> |
| 28 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/28.jpg" width="150"/> |
| 29 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/29.jpg" width="150"/> |
| 30 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/solo/30.jpg" width="150"/> |

### Duo (1–50)

| Lobby | Preview |
|-------|---------|
| 1 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/1.jpeg" width="150"/> |
| 2 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/2.jpeg" width="150"/> |
| 3 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/3.jpeg" width="150"/> |
| 4 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/4.jpeg" width="150"/> |
| 5 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/5.jpeg" width="150"/> |
| 6 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/6.jpeg" width="150"/> |
| 7 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/7.jpeg" width="150"/> |
| 8 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/8.jpeg" width="150"/> |
| 9 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/9.jpeg" width="150"/> |
| 10 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/10.jpeg" width="150"/> |
| 11 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/11.jpeg" width="150"/> |
| 12 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/12.jpeg" width="150"/> |
| 13 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/13.jpeg" width="150"/> |
| 14 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/14.jpeg" width="150"/> |
| 15 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/15.jpeg" width="150"/> |
| 16 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/16.jpeg" width="150"/> |
| 17 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/17.jpeg" width="150"/> |
| 18 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/18.jpeg" width="150"/> |
| 19 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/19.jpeg" width="150"/> |
| 20 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/20.jpeg" width="150"/> |
| 21 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/21.jpeg" width="150"/> |
| 22 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/22.jpeg" width="150"/> |
| 23 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/23.jpeg" width="150"/> |
| 24 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/24.jpeg" width="150"/> |
| 25 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/25.jpeg" width="150"/> |
| 26 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/26.jpeg" width="150"/> |
| 27 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/27.jpeg" width="150"/> |
| 28 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/28.jpeg" width="150"/> |
| 29 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/29.jpeg" width="150"/> |
| 30 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/30.jpeg" width="150"/> |
| 31 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/31.jpeg" width="150"/> |
| 32 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/32.jpeg" width="150"/> |
| 33 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/33.jpeg" width="150"/> |
| 34 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/34.jpeg" width="150"/> |
| 35 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/35.jpeg" width="150"/> |
| 36 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/36.jpeg" width="150"/> |
| 37 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/37.jpeg" width="150"/> |
| 38 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/38.jpeg" width="150"/> |
| 39 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/39.jpeg" width="150"/> |
| 40 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/40.jpeg" width="150"/> |
| 41 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/41.jpeg" width="150"/> |
| 42 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/42.jpeg" width="150"/> |
| 43 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/43.jpeg" width="150"/> |
| 44 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/44.jpeg" width="150"/> |
| 45 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/45.jpeg" width="150"/> |
| 46 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/46.jpeg" width="150"/> |
| 47 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/47.jpeg" width="150"/> |
| 48 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/48.jpeg" width="150"/> |
| 49 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/49.jpeg" width="150"/> |
| 50 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/duo/50.jpeg" width="150"/> |

### Squad 4 (1–17)

| Lobby | Preview |
|-------|---------|
| 1 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/1.jpeg" width="250"/> |
| 2 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/2.jpeg" width="250"/> |
| 3 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/3.jpeg" width="250"/> |
| 4 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/4.jpeg" width="250"/> |
| 5 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/5.jpeg" width="250"/> |
| 6 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/6.jpeg" width="250"/> |
| 7 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/7.jpeg" width="250"/> |
| 8 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/8.jpeg" width="250"/> |
| 9 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/9.jpeg" width="250"/> |
| 10 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/10.jpeg" width="250"/> |
| 11 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/11.jpeg" width="250"/> |
| 12 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/12.jpeg" width="250"/> |
| 13 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/13.jpeg" width="250"/> |
| 14 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/14.jpeg" width="250"/> |
| 15 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/15.jpeg" width="250"/> |
| 16 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/16.jpeg" width="250"/> |
| 17 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad4/17.jpeg" width="250"/> |

### Squad 5 (1–24)

| Lobby | Preview |
|-------|---------|
| 1 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/1.jpeg" width="250"/> |
| 2 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/2.jpeg" width="250"/> |
| 3 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/3.jpeg" width="250"/> |
| 4 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/4.jpeg" width="250"/> |
| 5 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/5.jpeg" width="250"/> |
| 6 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/6.jpeg" width="250"/> |
| 7 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/7.jpeg" width="250"/> |
| 8 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/8.jpeg" width="250"/> |
| 9 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/9.jpeg" width="250"/> |
| 10 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/10.jpeg" width="250"/> |
| 11 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/11.jpeg" width="250"/> |
| 12 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/12.jpeg" width="250"/> |
| 13 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/13.jpeg" width="250"/> |
| 14 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/14.jpeg" width="250"/> |
| 15 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/15.jpeg" width="250"/> |
| 16 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/16.jpeg" width="250"/> |
| 17 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/17.jpeg" width="250"/> |
| 18 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/18.jpeg" width="250"/> |
| 19 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/19.jpeg" width="250"/> |
| 20 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/20.jpeg" width="250"/> |
| 21 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/21.jpeg" width="250"/> |
| 22 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/22.jpeg" width="250"/> |
| 23 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/23.jpeg" width="250"/> |
| 24 | <img src="https://raw.githubusercontent.com/Napoleon-Fibonacci/fake-ff-v2/main/assets/lobby/squad5/24.jpeg" width="250"/> |

## Changelog

### 1.0.2
- Perbaiki gambar preview di README (sekarang dari repo ini, tidak lagi broken image)

### 1.0.1
- **Baru:** mode **Duo** (2 pemain) dengan 50 lobby — `generateDuo()` atau kirim 2 nama tanpa `mode`
- Kalibrasi koordinat duo per-lobby (1200×2133, 1200×2135, 1080×1920), termasuk override pan/badge/ikon mic
- Export baru: `generateDuo`

### 1.0.0
- Rilis awal `fake-ff-v2`: Solo (30 lobby), Squad 4 (17), Squad 5 (24)

## License

MIT © [Ditzzx](https://github.com/Napoleon-Fibonacci)
