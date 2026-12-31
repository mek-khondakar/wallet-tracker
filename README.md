# My Money Tracker · 1.1.2

[Open the live app](https://mek-khondakar.github.io/wallet-tracker/) · [Portfolio](https://mek-khondakar.github.io/Emran-portfolio/#projects)

A bilingual browser app for everyday spending in Bangladesh. Track cash and bKash side by side, see where your money went and plan the rest of the month.

![Desktop overview with a navy balance card and monthly budget](docs/desktop-preview.jpg)

## First steps

1. Open **More → Opening balances** to record money you already have without counting it as income.
2. Use **+** to record income or an expense. Select the wallet, category and date.
3. Choose **Wallet → Transfer** to move money between cash and bKash. Only the optional fee counts as spending. The app records the transfer locally and does not move real money.
4. Set monthly and category budgets. Explore the calendar, spending breakdown and balance trend under **Analytics**.
5. Open **More → Statements** for a filtered wallet history and PDF or CSV exports.

<img src="docs/mobile-preview.jpg" width="310" alt="Mobile layout with floating navigation">

## Data and backups

Records stay in the current browser. The published files include no personal transactions. There is no account or cloud sync. Browser data can be cleared. A downloaded file and the hosted app may use different storage.

- Export JSON before moving between devices or clearing storage. Import it from **More** and review the merge counts. The main JSON file is readable by anyone who has it.
- Private savings are separate from daily balances, reports and main backups. Use the separate encrypted backup for those records and keep the PIN safe. Unencrypted reports need to be protected separately.
- Use sample entries on shared devices. This site shares its GitHub Pages origin with other projects by the same owner.

## Run locally

Download [index.html](https://github.com/mek-khondakar/wallet-tracker/blob/main/index.html) and open it in a modern browser. No build step is required. The HTML bundles its fonts, icons and reporting libraries. Browser support for storage, Web Crypto and downloads may vary when opening a local file.

## Release 1.1.2

- Added visual feedback during PIN verification and a brief unlock animation.
- Deposit and expense history now opens with 25 entries. Use Show more to browse older entries. Totals include all records.

## Release 1.1.1

Displayed amounts follow the selected language. Switching languages preserves stored amounts. The balance card’s wallet icon ignores short taps. Use Wallet in the navigation bar to manage transfers.

## Release 1.1

The navy balance card has slower motion and read-only cash and bKash totals. The Wallet page separates transfers from statements. This release also fixes monthly budget persistence and checks dependent entries before a transfer is edited or removed.

Built with HTML, CSS, JavaScript, localStorage, Web Crypto, html2canvas and jsPDF.

[MD Emran Khondakar](https://mek-khondakar.github.io/Emran-portfolio/) · [GitHub](https://github.com/mek-khondakar)
