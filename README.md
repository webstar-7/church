# NYANSATEK Church & Association

Members and groups, tithes, offerings and dues with receipts, pledges, services and attendance, and giving statements.
Served at https://webstar-7.github.io/church/ and sold through https://nyansatek.systems/product-church.html (GH₵200/month, GH₵2,000/year).

- **Live edition** (default): owners sign in with their email, staff with a username the owner creates in Settings › Users.
  Roles: Administrator, Financial secretary and Secretary (the secretary does not see giving). Groups and types of giving are set in Church setup.
  Data lives in the shared business-apps backend in the nyansatek-misc Supabase project (`public.biz_*`), with a copy on the device for offline use.
- **Demo** (`#demo`): the sample business, stored only in the browser. The Template Apps tile in Resources opens this.

`cloud.js` is the sign-in, sync and offline layer shared by all the business apps (the copy in the accounts repo is the original).
