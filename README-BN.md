# AOS All in One — Windows EXE build

এই প্রজেক্টে আপনার দেওয়া `index.html` ফাইলটি Electron দিয়ে Windows Desktop App হিসেবে প্যাকেজ করার সেটআপ রাখা হয়েছে। মূল HTML-এর ডিজাইন/কনটেন্ট পরিবর্তন করা হয়নি।

## মোবাইল থেকে EXE তৈরি (GitHub Actions)

1. GitHub-এ নতুন একটি repository তৈরি করুন (যেমন `AOS-All-in-One`)।
2. এই ZIP-এর ভেতরের সব ফাইল repository-তে upload করুন। `.github/workflows/build.yml` ফাইলের path ঠিক একই রাখতে হবে।
3. Repository-র **Actions** tab খুলুন।
4. **Build Windows EXE** workflow নির্বাচন করে **Run workflow** চাপুন।
5. Build সফল হলে workflow run-এর নিচে **Artifacts** থেকে `AOS-All-in-One-Windows` ZIP ডাউনলোড করুন।
6. ZIP খুললে দুটি EXE পাওয়া উচিত:
   - `AOS All in One Setup ... .exe` — ইনস্টলার
   - `AOS All in One ... .exe` — Portable সংস্করণ

## গুরুত্বপূর্ণ

- EXE তৈরি ও চালানোর জন্য Windows x64 লক্ষ্য করা হয়েছে।
- সফটওয়্যারটির ওয়েবসাইট, Google Fonts, ছবি, YouTube ভিডিও এবং অন্যান্য অনলাইন লিংক ইন্টারনেটের মাধ্যমে চলবে।
- বাহ্যিক ওয়েবসাইটের বাটনগুলো ডিফল্ট ব্রাউজারে খুলবে; মূল অ্যাপ উইন্ডো বন্ধ হবে না।
- এই HTML-এ তৃতীয় পক্ষের ওয়েবসাইট এবং YouTube iframe আছে। তাদের সেবা/নেটওয়ার্ক/অ্যাকাউন্টের নিয়ম অনুযায়ী কিছু কনটেন্ট কাজ করতে পারে।
- API key এই HTML-এ দেখা যায়নি। ভবিষ্যতে কোনো secret key যোগ করলে সেটি সরাসরি HTML বা EXE-তে রাখবেন না; backend/server-side-এ রাখুন।
- GitHub Actions-এ build করতে GitHub account ও internet connection লাগবে।
