# National Sports Zone — GitHub Pages Website

Play • Wear • Be Inspired

এটা National Sports Zone-এর static website (HTML + CSS + JavaScript)। GitHub Pages-এ free live করা যাবে।

## কী কী আছে

- Dark navy blue design, পুরো website English
- ৮টা jersey: England (Tk 350 Sale, ৫ রঙ, Size L), Italy (১০ রঙ), Argentina, Brazil, France, Argentina Black, Croatia, Real Madrid (৪ রঙ) — বাকিগুলো Tk 400, Size S–XXL
- ভুল বানানেও কাজ করা search (যেমন: Arjentina jershy)
- Category, Featured, New Arrivals, Best Selling, product detail page (রঙ/size/quantity)
- Cart, Wishlist, Checkout
- Payment: Cash on Delivery, bKash, Nagad — 01878575412
- Delivery: লক্ষ্মীপুরের ভেতরে Tk 50, বাইরে Tk 150
- Order WhatsApp-এ যাবে (01878575412)
- Our Team: ৯ জন, group ছবি + আলাদা card, click করলে profile
- Contact, Help & Support, FAQ, Become a Seller, Reviews, About
- ঠিকানা: South Station, Lakshmipur Sadar, Lakshmipur - 3700, Bangladesh

## GitHub Pages-এ live করার ধাপ (বাংলায়)

১. https://github.com -এ যাও, তোমার account দিয়ে login করো। Account না থাকলে Sign up করে বানাও।

২. উপরে ডানদিকে **+** চিহ্নে click করে **New repository** বেছে নাও।

৩. Repository name দাও: `national-sports-zone`
   - **Public** রাখো (Private হলে free Pages হবে না)।
   - নিচের **Create repository** button-এ click করো।

৪. পরের page-এ **uploading an existing file** লেখাটায় click করো।
   (অথবা repository খুলে **Add file → Upload files**)

৫. ZIP file-টা আগে computer/phone-এ extract (খুলে) নাও। তারপর ভেতরের সবকিছু upload করো:
   - `index.html`
   - `assets` folder-টা পুরোটা (ছবিগুলো এর ভেতরে)
   - `README.md` (এই file)
   - `.nojekyll` file

   ⚠️ খেয়াল রেখো: `index.html` যেন repository-র একদম বাইরে (root-এ) থাকে, কোনো folder-এর ভেতরে না থাকে।

৬. নিচে **Commit changes** button-এ click করো। Upload শেষ হওয়া পর্যন্ত অপেক্ষা করো।

৭. Repository-র উপরে **Settings**-এ click করো।

৮. বামদিকের menu থেকে **Pages**-এ click করো।

৯. **Branch**-এর জায়গায় `main` বেছে নাও, পাশে `/ (root)` রাখো, তারপর **Save** করো।

১০. ১–২ মিনিট অপেক্ষা করো। একই Pages page-এর উপরে তোমার live link দেখাবে, এমন:
    `https://তোমার-username.github.io/national-sports-zone/`

১১. Link-টা খুলে দেখো website ঠিকমতো এসেছে কিনা। এই link-টাই customer-দের দিতে পারবে, Facebook page-এও বসাতে পারবে।

## পরে বদল করতে চাইলে

- দাম/জার্সি বদলাতে: `index.html` file-এর ভেতরে `PRODUCTS` লেখা অংশটা edit করো।
- নতুন ছবি দিতে: `assets` folder-এ ছবি upload করে PRODUCTS-এ ছবির নাম বসাও।
- GitHub-এ file বদলালেই (Commit করলেই) ১–২ মিনিটে live website-ও বদলে যাবে।

## সৎ কথা: static version-এর সীমা

এটা static website, তাই আসল website-এর মতো **server admin panel, database, login account আর order save হওয়ার ব্যবস্থা এখানে নেই** — GitHub Pages শুধু page দেখাতে পারে, পেছনে server চালাতে পারে না।

তাই এই version-এ customer order করলে order-এর সব detail (জার্সি, রঙ, size, দাম, delivery, নাম, mobile, ঠিকানা) **WhatsApp-এ তোমার নম্বরে (01878575412) message হয়ে আসবে**। Customer শুধু Send চাপবে, তুমি WhatsApp-এই order confirm করবে। Cart আর Wishlist customer-এর নিজের phone/browser-এ save থাকে।

Admin panel দিয়ে jersey add/edit, order list, customer list — এগুলো আসল website-এই থাকবে। এই GitHub version-টা হলো সবার জন্য public live shop, যেখান থেকে customer দেখে WhatsApp-এ order করবে।

## যোগাযোগ

National Sports Zone
South Station, Lakshmipur Sadar, Lakshmipur - 3700, Bangladesh
Phone / WhatsApp / bKash / Nagad: 01878575412
Email: abdullahalif259@gmail.com
Facebook: https://www.facebook.com/nationalsportszone
