শাহীন আলম প্রাইভেট সেন্টার — GitHub Pages প্যাকেজ

এই প্যাকেজে রয়েছে:
- index.html — মূল ওয়েবসাইট
- admin.html — আলাদা Admin Panel
- firebase-config.js — Firebase সংযোগ
- Google verification HTML ফাইল
- firestore.rules.txt — বর্তমান Firestore rules-এর কপি (Firebase Console-এ আগে থেকেই সঠিক rules থাকলে পুনরায় publish করবেন না)
- .nojekyll — GitHub Pages-এ সরাসরি static files প্রকাশের জন্য

প্রকাশের আগে গুরুত্বপূর্ণ:
1. GitHub Pages-এর ফ্রি ব্যবহারে repository Public রাখতে হয়। ফলে এই repository-র ফাইল সবাই দেখতে পারবে। এখানে কোনো password, private key বা ব্যক্তিগত নথি যোগ করবেন না।
2. Firebase web config browser-এ প্রকাশ্য থাকে; নিরাপত্তা Firestore Rules ও Firebase Authentication দিয়ে নিশ্চিত করতে হবে।
3. GitHub Pages চালু হওয়ার পর Firebase Console > Authentication > Settings > Authorized domains-এ আপনার GitHub Pages host (যেমন USERNAME.github.io) যোগ করতে হবে; না হলে Google sign-in ব্যর্থ হতে পারে।
4. নতুন GitHub Pages URL পাওয়া গেলে canonical URL, robots.txt এবং sitemap.xml সঠিক ঠিকানা দিয়ে তৈরি করতে হবে। এই প্যাকেজে পুরোনো Netlify URL-এর canonical/sitemap রেফারেন্স সরানো হয়েছে।

প্রকাশের সহজ পদ্ধতি:
1. GitHub-এ নতুন Public repository তৈরি করুন; নাম দিন shaheen-alam-private-center (অথবা আপনার পছন্দের নাম)।
2. ZIP Extract করে ভেতরের সব ফাইল ও .nojekyll repository-র একদম root-এ Upload files দিয়ে আপলোড করুন। index.html যেন root-এ থাকে, আলাদা সাবফোল্ডারে নয়।
3. Commit changes চাপুন।
4. Repository > Settings > Pages-এ যান। Build and deployment > Source-এ Deploy from a branch নির্বাচন করুন। Branch: main এবং Folder: /(root) দিয়ে Save করুন।
5. GitHub Pages URL প্রকাশ হলে সেটি দিয়ে সাইট পরীক্ষা করুন। প্রকাশ হতে কয়েক মিনিট লাগতে পারে।

ঠিকানা সাধারণত: https://USERNAME.github.io/REPOSITORY/
Admin Panel: https://USERNAME.github.io/REPOSITORY/admin.html

দ্রষ্টব্য: GitHub Pages শুধু static hosting। এই সাইটের ডেটা/লগইন Firebase-এ চলে; Firebase সেটিংস ও অনুমোদিত ডোমেইন আলাদাভাবে ঠিক রাখতে হবে।


নতুন ডিজাইন: 3D প্রিমিয়াম থিম এবং logo-3d.png যুক্ত করা হয়েছে।
