শাহীন আলম প্রাইভেট সেন্টার — পূর্ণ ওয়েবসাইট (সংশোধিত প্যাকেজ)

এই ZIP-এ আগের প্রয়োজনীয় ফিচারগুলো একসঙ্গে রাখা হয়েছে:
• Home, About, Courses, Features, Contact
• Online Admission আবেদন
• Online Marksheet (Roll + Registration দিয়ে ফলাফল দেখা ও প্রিন্ট)
• Admin Panel: Google sign-in, marksheet, admission applications, notices, PDF suggestions, slider ও website content edit
• Notice, PDF suggestion ও routine section
• Facebook link এবং ফোন নম্বর: 01828260809, 01728520084
• SEO files: robots.txt, sitemap.xml, Google verification file

Netlify-তে আপলোড:
১. এই ZIP-টি Extract না করেও Netlify manual deploy-তে ZIP হিসেবে নির্বাচন করতে পারেন; অথবা Extract করে ভেতরের সব ফাইল একসঙ্গে drag-and-drop করুন।
২. index.html অবশ্যই সাইটের root/main folder-এ থাকবে। ZIP-এর ভেতরে আলাদা parent folder তৈরি করবেন না।
৩. Netlify deploy শেষ হলে Production deploy-এর Access/Visitor access যদি Private থাকে, সেটি Public করুন। ZIP আপলোড করলেই Private access পরিবর্তন হয় না।
৪. Firebase Console-এর Firestore Rules আগে থেকে কাজ করলে শুধু এই ZIP-এর firestore.rules.txt কপি করে নতুন করে Publish করবেন না। নিয়ম বদলানোর আগে বর্তমান Rules ব্যাকআপ ও যাচাই করুন।
৫. Admin প্যানেল: আপনার ওয়েবসাইটের শেষে /admin.html লিখে খুলুন। Admin sign-in অনুমোদিত Google account দিয়ে করুন।

নোট: এই ZIP-এ SMS/OneSignal স্বয়ংক্রিয় নোটিফিকেশন নেই। Google Search-এ ইনডেক্স হতে সময় লাগে; Google Search Console থেকে sitemap জমা দিতে হবে।
