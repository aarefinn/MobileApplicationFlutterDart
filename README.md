# 🍳 Reciper – Your Ultimate Kitchen Companion 📱

**Reciper** is a simple yet powerful **recipe management mobile application** built with **Flutter & Dart**.  
It allows users to organize, import, and share their favorite recipes in one elegant and easy-to-use interface.

---

## ✨ Features

- 📝 **Organize Recipes** – Save and categorize all your favorite dishes in one place.  
- 🌐 **Import from the Web** – Automatically extract recipes from popular cooking websites using the [recipe_extractor](https://github.com/judemont/recipe_extractor) Dart package.  
- 🧾 **Edit & Customize** – Modify imported recipes to suit your personal preferences.  
- 📤 **Export & Share** – Generate and share recipe files or back them up easily.  
- 🎨 **Modern UI Design** – Styled using the [Catppuccin Flutter theme](https://github.com/catppuccin/catppuccin) for a delightful experience.  
- 🆓 **Open Source & Ad-Free** – 100% free, transparent, and privacy-friendly.  

---

## 🌍 Supported Recipe Sites

| Website | Supported |
|----------|------------|
| allrecipes.com | ✅ |
| bbcgoodfood.com | ✅ |
| marmiton.org | ✅ |
| recipetineats.com | ✅ |
| simplyrecipes.com | ✅ |
| swissmilk.ch | ✅ |
| topsecretrecipes.com | ✅ |

> More sites coming soon!

---

## 🧰 Tech Stack

- **Framework:** Flutter (Dart SDK ≥ 3.3.1)  
- **Database:** SQLite (via `sqflite` & `sqflite_common`)  
- **Dependencies:**  
  - `recipe_extractor` – website recipe parsing  
  - `path_provider`, `file_selector` – file management  
  - `share_plus`, `url_launcher` – sharing and web integration  
  - `pdf` – export recipes as PDF  
  - `wakelock_plus` – prevent screen from sleeping  
  - `catppuccin_flutter` – modern UI theming  

---

## 🚀 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/aarefinn/MobileApplicationFlutterDart.git
   cd MobileApplicationFlutterDart

2. Install dependencies
    flutter pub get
3. Run the app
    flutter run

    📱 Screenshots
| Home                                                           | Recipe Details                                                    | Import Recipe                                                     | Saved Recipes                                                    |
| -------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------- |
| ![Home](fastlane/metadata/en-US/images/phoneScreenshots/1.jpg) | ![Recipe](fastlane/metadata/en-US/images/phoneScreenshots/2.jpeg) | ![Import](fastlane/metadata/en-US/images/phoneScreenshots/3.jpeg) | ![Saved](fastlane/metadata/en-US/images/phoneScreenshots/4.jpeg) |


🧑‍💻 Developed By

Syed Shamsul Arefin
Web & Mobile Developer | Flutter Enthusiast
📍 Bangladesh
🔗 syedarefin.dev

📄 License

This project is licensed under the MIT License
.
Feel free to fork, modify, and contribute!

❤️ Contribute

Have ideas for improvement or new features?
Open a pull request or start a discussion — contributions are always welcome!

"Transform your cooking experience with Reciper — your personal kitchen companion!" 🍽️


---

✅ **Next steps for you:**
1. Create your GitHub repo:  
   `aarefinn/MobileApplicationFlutterDart`
2. Push your project:
   ```bash
   git init
   git remote add origin https://github.com/aarefinn/MobileApplicationFlutterDart.git
   git add .
   git commit -m "Initial commit - Reciper Flutter App"
   git push -u origin main
