# Easel legal documents

The Impressum (legal notice, DDG), Datenschutzerklärung (privacy policy,
DSGVO/GDPR) and Nutzungsbedingungen (terms of use) for Easel – Carousels &
Stories, an app in development for iPhone, iPad and Mac that lays out
Instagram carousels and stories from your own photos and text, in German and
English. The German terms of use are the binding version. This repo is the
only copy: the website's footer links here, and the app and the privacy
policy URL in App Store Connect will point here too.

## Published at

GitHub Pages serves `main` from the repo root:
<https://easel-carousels-stories.github.io/easel-legal-docs/>

| Document | German | English |
|---|---|---|
| Impressum | [impressum.de.html](https://easel-carousels-stories.github.io/easel-legal-docs/impressum.de.html) | [impressum.en.html](https://easel-carousels-stories.github.io/easel-legal-docs/impressum.en.html) |
| Datenschutzerklärung | [datenschutzerklaerung.de.html](https://easel-carousels-stories.github.io/easel-legal-docs/datenschutzerklaerung.de.html) | [datenschutzerklaerung.en.html](https://easel-carousels-stories.github.io/easel-legal-docs/datenschutzerklaerung.en.html) |
| Nutzungsbedingungen | [nutzungsbedingungen.de.html](https://easel-carousels-stories.github.io/easel-legal-docs/nutzungsbedingungen.de.html) | [nutzungsbedingungen.en.html](https://easel-carousels-stories.github.io/easel-legal-docs/nutzungsbedingungen.en.html) |

If a file is renamed or the site moves, change the app's `LegalLinks` (in
the private app repo, [easel](https://github.com/Easel-Carousels-Stories/easel))
in the same release, and the footer links in
[easel-webpage](https://github.com/Easel-Carousels-Stories/easel-webpage).

## Editing

- **Keep both languages in sync.** Any sentence changed in one language
  changes in the other in the same commit, and the sections stay in the same
  order.
- Update the "Stand" / "Last updated" date in both files of a document when
  its content changes.
- **The terms of use carry a version number** ("Version 2" next to the date).
  The app will ask every user to agree to the terms before they use it, and
  a `TermsOfUse.version` in the app repo will mirror this number. A change
  that affects users' rights or duties bumps the version in both files and in
  the app in the same release, so the app asks again. Keep the version it
  replaces as an archive copy, `nutzungsbedingungen-v<N>.de.html` and
  `nutzungsbedingungen-v<N>.en.html` (`<N>` is that version's number), so
  what a user agreed to stays readable. Typos and pure clarifications keep
  the version. Until the app's first release the terms may still be revised
  without a new version, as they say themselves.
- The agreement in the app reads "I agree to the Terms of Use" (a
  declaration, as German law requires), never "I have read".
- **Keep the documents true to the app.** The privacy policy names every
  place data leaves the device. Today, with the app still in development,
  its section "The Easel App (in Development)" says so in one honest
  section: photos and text processed on the device, projects and templates
  planned to sync through the user's private iCloud database, no account, no
  analytics, no ads, no tracking. The rest covers this site, the website, the
  feedback form, Vercel and GitHub. Before the first release, that section
  becomes the app's own sections (the photos it reads, what it stores on the
  device, iCloud with Apple as the provider, the export, Send Feedback), each
  with what it is, the provider and its privacy link, the types of data, the
  data subjects, the purpose, retention and the legal basis, matched to the
  app's privacy manifest and the App Privacy label in App Store Connect. A
  later change that adds a place data goes (shared blueprints, a public
  gallery, a new service or request) updates the policy in both languages in
  the same release.
- Each file is a standalone page: a short shared header (charset, viewport,
  `style.css`, language switch) around the document text. Edit only the text
  between the language switch and `</main>`.
- The privacy policy is adapted from text made with Datenschutz-Generator.de
  (Dr. Thomas Schwenke) and the Impressum follows eRecht24. Keep the generator
  attribution at the end of the privacy policy; the free generator licence
  requires it. For that reason this repo has no open-source licence.
- `.nojekyll` makes Pages serve the files exactly as committed.
- This repo has only `main`, and a push publishes: push only an approved
  change. Commits use the app repo's bracket tags (`[+]`, `[-]`, `[*]`,
  `[#]`), one line, no trailers.

## The Light Table

The Light Table, Easel's community gallery (from the app's 1.1), is covered
by:

- the terms of use, §§ 6–9: publishing and nicknames, rights in published
  content, the rules and zero tolerance, and reporting, blocking and
  moderation. They raised the terms to Version 2, so the app asks every user
  to agree again;
- the privacy policy's "Light Table" section, the notice item under "Contact
  and Inquiry Management", and Apple (CloudKit) under the third-party
  providers;
- the Impressum's point of contact under the Digital Services Act.

Keep them true to the app's design (`docs/LIGHT_TABLE.md` in the private app
repo), its privacy manifest and its App Privacy label. In particular, the
reasons a blueprint can be reported, rejected or removed for match the rules
in terms § 8, and the retention periods in the privacy policy (six months for
reports, notices and rejected or removed records; exclusions while they last)
match what the moderator's tools delete.

**The Digital Services Act** (Regulation (EU) 2022/2065). The Light Table
stores what users provide and shows it to the public: a hosting service and
an online platform (Art. 3(g)(iii) and 3(i)). Easel is a micro-enterprise
(Art. 19; Recommendation 2003/361/EC: fewer than 10 people and at most
€2 million a year), so these duties apply:

| Article | Duty | Where |
|---|---|---|
| 11, 12 | Points of contact for authorities and users | Impressum |
| 14 | Terms that describe the content rules, moderation and measures | Terms §§ 6–9 |
| 16 | Notice and action, open to anyone, by email | Terms § 9(2); privacy policy, "Contact and Inquiry Management" |
| 17 | A statement of reasons for every rejection, removal and exclusion | Terms § 9(5); shown in the app |
| 18 | Telling the authorities about suspected crimes that threaten life or safety | Terms § 9(3) |

A micro-enterprise is exempt from the transparency reports (Art. 15(2)) and
from Arts. 20–28 except 24(3): internal complaint handling, out-of-court
dispute settlement, trusted flaggers, measures against misuse, publishing
user numbers and sending statements of reasons to the Commission's database,
dark patterns, advertising, recommender systems and the protection of minors.
Art. 24(3) still applies: user numbers when the Bundesnetzagentur (Germany's
Digital Services Coordinator) or the Commission asks. If Easel ever stops
being a micro or small enterprise, the exempt duties apply.
