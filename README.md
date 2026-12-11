# MedVault — Client

Web app for **MedVault**, a shared place for a family's medical records.

Medical papers end up everywhere: emails, photos on someone's phone, PDFs from different doctors and countries. MedVault keeps them in one place, sorted by category, and lets you share them with the people who help you take care of someone.

- Create a **medical profile** for each person you look after (yourself, a parent, a child).
- Add the **categories** that person needs (blood tests, prescriptions, dentist, imaging and more) and upload documents as PDF or image, with a date, language and notes.
- **Share a profile** with someone else by email, as an editor (can upload and edit) or a viewer (can only read). Change their role or remove them at any time.
- Manage your account: avatar, username, email, password, or delete it.

**Live app:** https://medvault-taupe.vercel.app

**Stack:** React 19 · Vite · React Router 7 · Tailwind CSS 4 · shadcn/ui (Radix) · axios · date-fns · lucide

The API lives in [MedVault-server](https://github.com/ale-almonacid/MedVault-server).

I designed and built MedVault on my own in four days (September 2026), as my full-stack project at the Ironhack Web Development Bootcamp.

---

## How it works

```
MedVault-client (this repo)  ──►  MedVault-server  ──►  MongoDB      users, profiles, documents
                                                   ──►  Cloudinary   uploaded files and avatars
```

- Login uses a JWT. It is saved in the browser and sent with every request.
- `ProtectedRoute` sends logged-out users to `/login`, and `AnonRoute` sends logged-in users to `/dashboard`.
- Three React contexts hold the shared state: `AuthContext` (who is logged in), `MedicalProfileContext` and `DocumentContext`.

---

## Pages

| Route | What it shows |
|---|---|
| `/signup`, `/login` | Create an account or log in |
| `/dashboard` | All the medical profiles you own or that were shared with you |
| `/medical-profile/:id` | One person's categories |
| `/medical-profile/:id/:category` | The documents in that category, with search, upload, edit and delete |
| `/medical-profile/:id/authorised-users` | Who can see this profile, and as editor or viewer |
| `/user` | Your account settings |
| `*` | 404 |

---

## Getting started

You need Node.js 20+ and [MedVault-server](https://github.com/ale-almonacid/MedVault-server) running.

```bash
npm install
echo "VITE_SERVER_URL=http://localhost:5005" > .env
npm run dev            # opens on http://localhost:5173
```

---

## Project structure

```
src/
├── pages/                  One file per route
├── components/
│   ├── dashboard/          Profile cards, create profile modal
│   ├── medical-profile/    Category cards, add category, edit and delete profile
│   ├── categories/         Document cards, search, upload / edit / delete modals
│   ├── user-profile/       Avatar, username, email, password, delete account
│   ├── login-signup/       Forms
│   ├── navigation/         Navbar and avatar menu
│   └── ui/                 shadcn/ui components
├── context/                Auth, medical profiles, documents
├── constants/categories.js The 15 categories with their icon and colour
└── services/               The axios instance
```

---

## What I'd do next

- Encrypt documents before they leave the browser, so not even the server can read them.
- Read the text of a document (OCR) so you can search inside it.
- Translate documents, for families who see doctors in more than one country.

## Author

**Alejandra Almonacid**, Product Designer in Berlin · [Portfolio](https://www.alejandraalmonacid.com) · [LinkedIn](https://www.linkedin.com/in/alejandraalmonacid/)
