# Google Sheets + Supabase সংযোগ (বাংলা)

এই সংস্করণে Supabase মূল ডেটাবেস থাকবে। প্রতিটি Advance/Expense প্রথমে Supabase-এ সেভ হবে, তারপর একটি নিরাপদ Supabase Edge Function দিয়ে Google Sheets-এ কপি হবে। Google Sheets sync ব্যর্থ হলেও Supabase-এর মূল রেকর্ড থাকবে; স্ক্রিনে সতর্কবার্তা দেখাবে।

## ১) Google Sheet তৈরি
1. Google Drive-এ নতুন Google Sheet তৈরি করুন।
2. Sheet খুলে **Extensions → Apps Script** চাপুন।
3. `google-sheets/Code.gs` ফাইলের সম্পূর্ণ কোড Apps Script editor-এ paste করে Save করুন।
4. `setupSheets` function নির্বাচন করে Run চাপুন এবং Google permission দিন। Sheet-এ `Transactions` ও `People` tab তৈরি হবে।

## ২) Sync secret সেট করা
1. Apps Script editor-এ **Project Settings → Script Properties → Add script property** খুলুন।
2. Property: `SYNC_SECRET`
3. Value: নিজে তৈরি করা দীর্ঘ random secret (কমপক্ষে 32 অক্ষর)। এটি কাউকে দেবেন না।
4. Save করুন।

## ৩) Apps Script Web App deploy
1. **Deploy → New deployment** চাপুন।
2. Type: **Web app**
3. Execute as: **Me**
4. Who has access: **Anyone**
5. Deploy চাপুন এবং Web app URL কপি করুন।
6. URL-টি গোপন secret নয়; তবে শুধু Edge Function-এর server-side setting-এ রাখবেন।

## ৪) Supabase Edge Function deploy
আপনার কম্পিউটারে Supabase CLI ইনস্টল ও project link করা থাকতে হবে। এই প্রজেক্টের `project` folder থেকে চালান:

```bash
supabase functions deploy sync-google-sheets
```

তারপর Supabase Dashboard → Edge Functions → `sync-google-sheets` → Secrets-এ দুটি secret যোগ করুন:
- `GOOGLE_SHEETS_WEBHOOK_URL` = Apps Script Web app URL
- `GOOGLE_SHEETS_SYNC_SECRET` = Apps Script `SYNC_SECRET`-এ দেওয়া একই value

Supabase-এর `SUPABASE_URL` এবং `SUPABASE_ANON_KEY` Edge Functions runtime-এ স্বয়ংক্রিয়ভাবে থাকে।

## ৫) Frontend চালানো
আগের মতো `.env`-এ Supabase URL ও anon key রাখুন, তারপর:

```bash
npm install
npm run build
```

Build সফল হলে আপনার hosting provider-এ নতুন frontend deploy করুন। পুরোনো deployed build থাকলে সেটি নতুন build দিয়ে replace করতে হবে।

## ৬) পরীক্ষা
1. ওয়েব অ্যাপে login করুন।
2. একটি ছোট test Advance entry দিন।
3. Supabase-এর `advances` table এবং Google Sheet-এর `Transactions` tab-এ একই entry আছে কি না দেখুন।
4. একটি Expense entry দিয়েও পরীক্ষা করুন।
5. একই Supabase transaction retry হলে `Supabase ID` দেখে duplicate row যোগ হবে না।

## গুরুত্বপূর্ণ
- এই sync একমুখী: ওয়েব অ্যাপ → Supabase → Google Sheets। Google Sheet-এ হাতে edit করলে তা Supabase-এ ফেরত যাবে না।
- বর্তমান implementation-এ transaction-এর receipt file Google Sheets-এ upload হয় না; শুধু Supabase receipt path লেখা হয়।
- Sync ব্যর্থ হলে Supabase record মুছে যায় না। Apps Script/Supabase logs দেখে সমস্যা ঠিক করে পুনরায় sync করতে হবে।
- `Anyone` access Apps Script endpoint-কে internet থেকে reachable করে; random secret যাচাই করা হয়। Secret কখনো frontend `.env`-এ রাখবেন না।
- Delete বা edit করলে এই প্রথম সংস্করণে Google Sheet-এর পুরোনো row স্বয়ংক্রিয়ভাবে update/delete হয় না; এটি append-only mirror।
- আপনার Google account-এ deploy/authorize করার কাজ আপনাকেই করতে হবে; এই ZIP থেকে আমি আপনার account-এ সরাসরি deploy করতে পারি না।
