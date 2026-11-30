# Paisa: expense tracker for iPhone

A small, offline-first expense tracker you install on your iPhone from your own GitHub Pages site. There's no server and no account. Your data stays on your phone, **encrypted with your PIN**.

- **Log payments:** add them by hand, pay through GPay from the app, or paste bank/UPI SMS to log many at once
- **Auto categories:** an on-device learner picks the category from your own history
- **Recurring payments:** detects rent, subscriptions and bills, and shows when each is next due
- **Budgets:** a monthly total plus per-category limits, your daily pace, and how you compare with last month
- **Today dashboard:** today's date, how much you can spend today, spent today, this week against your weekly limit, payday countdown and upcoming bills
- **Plans:** Balanced (save 20%), Saver (30%) and Super saver (40%), or As usual, Trim and Tight without income; one tap sets all the limits
- **Fixed payments:** for fixed categories (Rent, Bills, EMI, or any category you mark as fixed), choose which month you're paying for and whether it repeats every month
- **Your own plan:** set how much to save; see your usual and the ideal spend for each category, then set your own limits (or let Paisa fill them)
- **Easy setup:** a 3-step setup the first time (income, monthly bills, savings goal) that sets your budget for you
- **Money in:** log salary and other income; the home screen shows in, out and what's left
- **Fixed bills:** set rent, EMI, Wi-Fi and so on, with due dates; a checklist on Home with one-tap Pay
- **Your categories:** add, rename or remove them, and mark each as a need or a want
- **Savings goals:** emergency fund, trips and so on, with progress and how much to save each month
- **Quick add:** recent places one tap away; undo after deleting; backup reminders
- **Smart suggestions:** suggests a budget from your last 3 months (or your income and savings goal), and gives tips on the home screen: safe to spend per day, overspending, rising categories and recurring costs
- **Splits:** equal splits with friends, balances, and settle-up through GPay
- **Excel reports:** `.xlsx` downloads for a month or for everything (Summary, Expenses, By category, Splits, Settlements)
- **Backup and restore:** as a JSON file

## Put it online (GitHub Pages)

```bash
git init && git add . && git commit -m "Paisa expense tracker"
git branch -M main
git remote add origin https://github.com/<you>/paisa.git
git push -u origin main
```

Then on GitHub, open **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
Your app will be at `https://<you>.github.io/paisa/`.

## Install on iPhone

Open the link in **Safari**, tap **Share**, then **Add to Home Screen**. It opens full-screen and works offline.

> Use the Home Screen icon every time. On iOS, the Home Screen app and a Safari tab keep **separate** storage, so entries made in one won't show in the other.
> Download a backup now and then from the Budget tab (**Save backup**). It's your safety net if you change phones or iOS clears the data.

## Security
- On first open you set a **PIN (4 to 8 digits)**. All data is encrypted with AES-256-GCM, using a key derived from your PIN (PBKDF2-SHA256, 310,000 rounds). The PIN itself is never stored.
- The app locks after 2 minutes in the background, or when you tap **Budget → Lock now**. After 5 wrong PINs, it makes you wait longer between tries.
- **Backups are encrypted** with the PIN you have when you save them. To restore one, you need that PIN.
- **Forgot your PIN?** It can't be recovered. *Forgot PIN → type ERASE* wipes this phone's data so you can start again, and then you can restore a backup if you remember its PIN.
- **Excel files are not encrypted**, so keep them somewhere private.
- The website link is public, but it only serves the empty app. Nobody else can see your data.

## Ways to log payments

1. **Pay from the app (best):** tap **+**, enter the amount, the place and their UPI ID, then tap **Save & pay in GPay**. GPay opens with everything filled in. When you come back, the app asks whether the payment went through.
2. **Paste bank SMS:** in your Messages app, copy one or more debit SMS from your bank, then go to **Log → Paste bank SMS**. The app reads the amount, payee, date and UPI reference, suggests a category, and skips credits and anything already logged.
3. **By hand:** for cash, card, or anything else.

### Why it can't log GPay payments automatically
Google Pay has no public API for your transaction history, and iOS doesn't let any app read your SMS. No App Store app can do this on iPhone either. Paying from the app or pasting SMS is the closest you can get.

### Optional: iOS Shortcut to open SMS straight in the app
The app accepts `?sms=<text>`. In **Shortcuts → Automation → Message**, trigger on messages containing "debited", add the action **URL** `https://<you>.github.io/paisa/?sms=` followed by the encoded message (use **URL Encode** on *Shortcut Input → Content*), then **Open URLs**.
Note: this opens in Safari, which has separate storage from the Home Screen app (see above). So it's mainly useful if you use Paisa as a Safari tab instead.

## How the "learning" works
All of this runs on your phone and nothing leaves it.

- **Category guesses** use a small naive Bayes classifier trained on your own logged expenses: words in the payee name, the note, and the UPI ID (the UPI ID is weighted strongly). Built-in keyword hints (Swiggy→Food, Uber→Transport, Airtel→Bills, …) act as weak starting knowledge that your history quickly overrides. Every time you correct a category, the next guess learns from it.
- **Recurring payments** are found by grouping payments to the same UPI ID or payee. A group counts as recurring if the median gap is about a week, a month or a quarter and the amount stays within roughly 20%.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS, JS) |
| `xlsx.mini.min.js` | SheetJS 0.18.5 (Apache-2.0), used to write the Excel files |
| `sw.js` | Service worker for offline use |
| `manifest.json`, `icon-*.png` | Home Screen app metadata and icons |

When you change `index.html`, bump `CACHE` in `sw.js` (`paisa-v2`, …) so phones pick up the new version.
