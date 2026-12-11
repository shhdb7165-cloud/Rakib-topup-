RAKIB TOPUP BD - Google Login Starter ZIP

এই ZIP-এ আছে:
- google-login.html: Firebase Authentication দিয়ে Google Login/Logout-এর নমুনা পেজ।

সেটআপ:
1. Firebase Console খুলুন: https://console.firebase.google.com/
2. আপনার তৈরি Project নির্বাচন করুন।
3. Authentication > Sign-in method > Google চালু করুন।
4. Project settings > General > Your apps থেকে Web app-এর Firebase config কপি করুন।
5. google-login.html ফাইলে firebaseConfig অংশে আপনার config বসান।
6. Authentication > Settings > Authorized domains-এ আপনার ওয়েবসাইটের ডোমেইন যোগ করুন।
   উদাহরণ: rakibtopupbd.bond
7. ফাইলটি ওয়েবসাইটে আপলোড করে HTTPS-এ চালান।

গুরুত্বপূর্ণ:
- এই ZIP একটি আলাদা starter login page; আপনার বর্তমান FFX.html-এ নিজে থেকে যুক্ত হবে না।
- এটি চালু করতে Firebase config ও Authorized domain সেটআপ লাগবে।
- Firebase Web config-এ apiKey দেখা যায়; কিন্তু Service Account private key, password বা অন্য গোপন key কখনো HTML-এ বসাবেন না বা কাউকে পাঠাবেন না।
- Google Login সফল হওয়া মানেই আপনার Top-up wallet-এ টাকা যোগ হওয়া নয়। Wallet balance বা payment verification-এর জন্য আলাদা নিরাপদ server-side ব্যবস্থা দরকার।
