# Evidence screenshots

<img width="1252" height="916" alt="Screenshot 2026-11-27 185419" src="https://github.com/user-attachments/assets/49480f31-4861-4fb0-aa8d-b008dbf6194f" />
<img width="1588" height="907" alt="Screenshot 2026-11-27 190044" src="https://github.com/user-attachments/assets/b473a273-2d4f-4620-9848-6129bebd7c32" />
<img width="1712" height="907" alt="Screenshot 2026-11-27 190357" src="https://github.com/user-attachments/assets/fae1162a-b1be-4059-9437-91429e761196" />
<img width="1712" height="912" alt="Screenshot 2026-11-27 190450" src="https://github.com/user-attachments/assets/a5a7af8f-d377-4d89-8533-a36d675e99db" />
<img width="1712" height="912" alt="Screenshot 2026-11-27 190752" src="https://github.com/user-attachments/assets/0dc6fe4b-c5e7-4398-b86d-241aae79fd4a" />
<img width="1712" height="906" alt="Screenshot 2026-11-27 193730" src="https://github.com/user-attachments/assets/ccb756b7-330e-406f-acbb-3829ee6392f8" />
<img width="1716" height="911" alt="Screenshot 2026-11-27 193759" src="https://github.com/user-attachments/assets/9452eabd-f1eb-403a-a4dd-0481de7bb5f2" />
<img width="1717" height="908" alt="Screenshot 2026-11-27 193838" src="https://github.com/user-attachments/assets/7a906c32-f95f-40de-9942-31b9068edd5f" />
<img width="1716" height="908" alt="Screenshot 2026-11-27 193852" src="https://github.com/user-attachments/assets/6e9eddfe-422f-4b0c-b8d6-99eb87892d1b" />
<img width="1715" height="907" alt="Screenshot 2026-11-27 195112" src="https://github.com/user-attachments/assets/e003fd86-169c-42ba-be75-b6b89f98dff2" />
<img width="1917" height="962" alt="Screenshot 2026-11-27 200219" src="https://github.com/user-attachments/assets/cf6ee28d-8301-44f9-a761-95a818e572ae" />
<img width="1917" height="970" alt="Screenshot 2026-11-27 200317" src="https://github.com/user-attachments/assets/76ebd8e2-255d-4faa-89b8-d7abb478603c" />
<img width="1917" height="962" alt="Screenshot 2026-11-27 200606" src="https://github.com/user-attachments/assets/3eec98ff-1285-469f-8a0b-5cc6afc532d7" />
<img width="1242" height="912" alt="Screenshot 2026-11-27 200730" src="https://github.com/user-attachments/assets/79a00d46-3ce9-4710-9899-d17c2f7f6c0f" />
<img width="1225" height="907" alt="Screenshot 2026-11-27 200753" src="https://github.com/user-attachments/assets/108d3833-d166-4ac0-9a62-56cfa7803523" />


Suggested naming pattern (adjust to match the actual screenshot content):

# Evidence Index
 
Place redacted screenshots in this folder using the filenames below (or renumber them 01–15 if you prefer sequential naming). Each is mapped to the finding it supports in [`../report/REPORT.md`](../report/REPORT.md).
 
> Redact patient identifiers (name, DOB) from any pathology report screenshot before committing it.
 
| Evidence file | Supports | Description |
|---|---|---|
| `Screenshot_2026-11-27_185419.png` | Finding 01 | `curl -I`, `robots.txt`, and `sitemap.xml` recon of the target |
| `Screenshot_2026-11-27_190044.png` | Methodology | `nslookup` / `dig` recon confirming DNS resolution |
| `Screenshot_2026-11-27_190357.png` | Methodology | Staff Login page (`/staff/login.php`) |
| `Screenshot_2026-11-27_190450.png` | Methodology | Patient Portal login page (`/patient/login.php`) |
| `Screenshot_2026-11-27_190752.png` | Methodology | Public Contact page (address, phone, email) |
| `Screenshot_2026-11-27_193730.png` | Finding 02 | `curl -D` response header capture, patient and staff login pages |
| `Screenshot_2026-11-27_193759.png` | Methodology | `grep` of form/input/button elements in saved login page HTML |
| `Screenshot_2026-11-27_193838.png` | Methodology | `sed` extract of staff login page form source |
| `Screenshot_2026-11-27_193852.png` | Finding 02 | Security header check across patient/staff login pages (headers absent) |
| `Screenshot_2026-11-27_195112.png` | Finding 03 | Authenticated Patient Portal "My lab reports" page — 3 encrypted PDFs |
| `Screenshot_2026-11-27_200219.png` | Finding 03 | Hash Calculator extracting pdf2john/hashcat-compatible hash |
| `Screenshot_2026-11-27_200317.png` | Finding 03 | Dictionary attack — password recovered: `123456` |
| `Screenshot_2026-11-27_200606.png` | Finding 03 | Dictionary attack — password recovered: `password` |
| `Screenshot_2026-11-27_200730.png` | Finding 04 | Decrypted pathology report — **redact identifiers before committing** |
| `Screenshot_2026-11-27_200753.png` | Finding 04 | Decrypted pathology report — **redact identifiers before committing** |


## Privacy and safety check

Do not commit screenshots containing patient records, medical information, employee salaries, shareholder personal details, passwords, API keys, cookies, session tokens, or other confidential data. Redact them before upload. If safe redaction is not possible, do not publish that screenshot.
