
```markdown
# MongoDB Shell এ লগইন
docker compose exec mongodb mongosh                           # MongoDB শেলে প্রবেশ
docker compose exec mongodb mongosh -u n8nuser -p n8npassword --authenticationDatabase admin   # ডাইরেক্ট লগইন (Auth সহ)

# Authentication ও DB সিলেকশন
use admin                                                      # Admin DB এ সুইচ
db.auth("n8nuser", "n8npassword")                              # ইউজার অথেন্টিকেশন
show dbs                                                       # সব ডেটাবেস দেখা
use noorinc                                                    # প্রোজেক্টের DB সিলেক্ট

# Collections সম্পর্কিত কমান্ড
show collections                                               # সব কালেকশন দেখা
db.createCollection("agingreports")                           # নতুন কালেকশন তৈরি
db.agingreports.insertMany([...])                             # একসাথে ডেটা ইনসার্ট

# ডেটা দেখা / ফিল্টার / কাউন্ট
db.agingreports.find().pretty()                               # সব ডেটা দেখানো
db.agingreports.find({ CustomerID: 1026 }).pretty()           # নির্দিষ্ট ফিল্টার
db.agingreports.countDocuments()                              # মোট ডকুমেন্ট সংখ্যা

# আপডেট / ডিলিট অপারেশন
db.agingreports.updateOne(                                    # ডেটা আপডেট
  { _id: "68ecfa..." },
  { $set: { BalanceAmount: 0 } }
)

db.agingreports.deleteOne({ _id: "68ecfa..." })               # ডেটা ডিলিট

# Exit
exit                                                           # MongoDB Shell থেকে বের হওয়া

# MongoDB Compass GUI কানেকশন
mongodb://n8nuser:n8npassword@localhost:27017/?authSource=admin   # Compass কানেকশন স্ট্রিং

```
