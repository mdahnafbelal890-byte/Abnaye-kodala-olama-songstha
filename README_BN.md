# আবনায়ে কোদালা ওলামা সংস্থা — Android প্রজেক্ট

এটি একটি প্রাথমিক Android Studio সোর্স প্রজেক্ট। এতে সদস্য লগইন, সদস্য তালিকা, চাঁদা/অনুদান/খরচের এন্ট্রি, আয়-ব্যয়ের সারাংশ এবং সেটিংসের ভিত্তি আছে।

## গুরুত্বপূর্ণ
এটি এখনো প্রস্তুত APK নয়। একাধিক সদস্যের জন্য একই ডেটা দেখতে Firebase সেটআপ আবশ্যক। Firebase ছাড়া অ্যাপ চালু হবে না।

## Android Studio-তে চালু করার ধাপ
1. Firebase Console-এ একটি নতুন project তৈরি করুন।
2. Android app যোগ করুন; Package name: `com.abnaye.kodala`
3. Firebase Authentication থেকে Email/Password চালু করুন।
4. Cloud Firestore database তৈরি করুন।
5. Firebase থেকে `google-services.json` ডাউনলোড করে `app/` ফোল্ডারে রাখুন।
6. `firestore.rules` ফাইলের নিয়ম Firebase Console-এর Firestore Rules-এ প্রকাশ করুন।
7. Android Studio-তে এই ফোল্ডার Open করে Gradle Sync দিন, তারপর Run/Build APK করুন।

## প্রথম অ্যাডমিন তৈরি
Firebase Authentication-এ প্রথম অ্যাডমিনের Email/Password account তৈরি করুন। এরপর Firestore-এর `users` collection-এ ওই UID নামে document তৈরি করে:
`role: "admin"`
দিতে হবে। হিসাবরক্ষকের জন্য `role: "treasurer"` এবং শুধু দেখার সদস্যের জন্য `role: "member"` দিন।

## অনুমতি
- `admin` ও `treasurer`: সদস্য/হিসাব/সেটিংস পরিবর্তন করতে পারবেন।
- `member`: লগইন করে তথ্য দেখতে পারবেন।
- নতুন ব্যবহারকারীর account অ্যাডমিন Firebase Authentication থেকে তৈরি করবেন।

## প্রাথমিক সেটিংস
মাসিক চাঁদা ডিফল্ট ১০০০ টাকা। সভাপতি ও সেক্রেটারির নাম Settings থেকে যোগ করা যাবে।

## পরবর্তী উন্নয়ন প্রয়োজন
মাসভিত্তিক সদস্য চাঁদা ও স্বয়ংক্রিয় বকেয়া, বার্ষিক ফিল্টার, PDF রিপোর্ট, সদস্য-ভিত্তিক পেমেন্ট হিস্ট্রি, পাসওয়ার্ড রিসেট, অ্যাডমিন UI এবং ব্যাকআপ যোগ করা উচিত।
