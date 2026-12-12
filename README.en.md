# Lunch Helper: Restaurant Picker and Lunch-Money Ledger (午饭小助手：抽饭店与饭钱记账)

[简体中文](README.md) | **English**

A small tool for coworkers who eat lunch together: a spinning wheel picks which restaurant to eat at today, and the lunch money is kept together with one coworker and deducted each day by what was actually spent. Amounts are in Canadian dollars (CAD). Plain HTML / CSS / JavaScript, with no dependencies and no build.

**[▶ Shared multi-user version (recommended)](https://claude.ai/artifact/6weheAjdWcavcL1BmKXZ1e)** · [Single-device version](https://lv5accelerator-xy.github.io/lunch-money/)

| Version | Where the data is stored | Best for |
| --- | --- | --- |
| Shared multi-user version | In the cloud; everyone sees the same copy, synced in real time | Managing the lunch money together |
| Single-device version | Only in your own browser | One person, no sign-in needed |

> The shared version requires signing in with a claude.ai account, and the page owner shares it with coworkers from the **Share** menu at the top right: people set as **Contributor** (can edit) can add restaurants and record entries; people set as **Viewer** (view only) can only see balances and the ledger.

## Features

### What's for lunch today (spinning wheel)
- Type in restaurant names by hand; you can add several at once (separated by commas, Chinese enumeration commas or line breaks), and duplicates are removed automatically.
- You need at least 2 restaurants to spin; wherever the wheel stops is where you eat.
- After the spin, one click takes you to the ledger page, with the restaurant name filled into the note automatically.
- The shared version saves the "Today's pick" (今日已抽中) result and who spun, so everyone can see it.

### Lunch-money ledger
- **Deposit**: record an entry when someone hands money to the coworker who keeps it; the balance goes up.
- **Expense**: record how much each day's lunch cost; it is deducted from the balance automatically.
- Shows the total balance and estimates, from average daily spending, how many more days it will last; when the balance is negative, it reminds you to top up.
- The ledger is grouped by date and shows each day's spending total, along with total deposits, total spending and this month's spending.
- Amounts are stored as whole numbers of cents, so there are no decimal rounding errors.
- If the page stays open past midnight, the default date switches to the new day automatically.

### Shared version only
- **Per-person accounts**: first add the members who eat together.
  - When depositing, choose who made the deposit.
  - When recording an expense, tick who ate; you can **split evenly** (leftover cents that don't divide evenly go one each to the first few people, so the total is exact to the cent) or **pay your own** (each person enters their own amount, and it is totaled automatically).
  - Each person has a balance card: how much they deposited, how much they ate and how much is left; a negative number means they should top up.
  - Members can be renamed or deactivated (once deactivated they no longer appear in the tick list, and their history is kept).
  - The ledger can be filtered by member to see one person's share details.
- **Edit history**: if you recorded something wrong, click "Edit" (编辑) to change it directly; the earlier version is kept and marked "edited by so-and-so".
- **Traceable deletes**: deleting doesn't actually erase data; tick "Show deleted" (显示已删除) to see who deleted it, and you can also restore it.
- **Permissions**: ordinary members can only edit and delete entries they recorded themselves; the money keeper (the page owner or an Editor) can change all records.
- **Activity log**: the latest 50 additions, edits, deletions, restores and member changes, with who did each one and when, are all visible.

> Permissions and the activity log are there to keep the accounts transparent and easy to trace, not as a strict security mechanism: anyone who can record entries can still technically bypass the page and change the data directly. Among coworkers, that is enough.

### Backups
- Single-device version: "Export backup" (导出备份) downloads a JSON file, and "Import backup" (导入备份) restores it (overwriting the current data).
- Shared version: in "Backup & import" (备份与导入) you can copy all the data (including members and splits), and you can also import JSON exported from the single-device or shared version (appended, not overwritten; members are merged by name).

## Running locally

Open `index.html` directly in a browser, or start a local server and visit <http://localhost:8000>:

```bash
python3 -m http.server 8000
```

`shared/lunch.html` only runs inside claude.ai; opening it directly shows a message that it "needs to be opened in claude.ai" (需要在 claude.ai 中打开).

## Repository layout

| Path | Contents |
| --- | --- |
| `index.html`, `style.css`, `app.js` | Page, styles and logic of the single-device version, with data stored in localStorage; this is what GitHub Pages publishes |
| `shared/lunch.html` | Source of the shared version, published on claude.ai and relying on claude.ai's shared database |
| `.nojekyll` | Lets GitHub Pages publish the static files directly |
| `LICENSE` | MIT License |

## Development and testing

There is no build step, and no automated tests yet. After a change, open `index.html` in a browser, spin the wheel once, record one deposit and one expense, then export a backup and import it, and confirm that the balance and the ledger match. After changing the shared version, do the same checks in the claude.ai preview.

## Releases

- **Single-device version**: in the repository's Settings → Pages, set Source to *Deploy from a branch*, branch `main`, folder `/ (root)`; it updates automatically after each push.
- **Shared version**: after editing `shared/lunch.html`, republish it in Claude to the same artifact link; the cloud data is not affected.

## Data format

Backup JSON of the single-device version:

```json
{
  "restaurants": [{ "name": "兰州拉面" }],
  "transactions": [
    { "type": "deposit", "amount": 50000, "date": "2026-11-17", "note": "小王存入", "created": 1794935802000 },
    { "type": "expense", "amount": 1850,  "date": "2026-11-17", "note": "兰州拉面", "created": 1794935900000 }
  ]
}
```

The shared version adds members and splits on top of this (`"version": 2`):

```json
{
  "version": 2,
  "members": [{ "id": "m1", "name": "小王", "active": true }, { "id": "m2", "name": "小李", "active": true }],
  "restaurants": [{ "name": "兰州拉面" }],
  "transactions": [
    { "type": "deposit", "amount": 10000, "date": "2026-11-18", "note": "", "created": 1794935802000, "member": "m1" },
    { "type": "expense", "amount": 1001,  "date": "2026-11-18", "note": "兰州拉面", "created": 1794935900000,
      "shares": { "m1": 501, "m2": 500 }, "split": "equal" }
  ]
}
```

- `type`: `deposit` for a deposit, `expense` for an expense
- `amount`: the amount, in **cents** (`1850` = $18.50)
- `date`: the entry date, `YYYY-MM-DD`
- `created`: creation time (millisecond timestamp), used to order entries on the same day
- `member`: member id of the person who deposited (shared version)
- `shares`: the amount (in cents) each member's share comes to, adding up to `amount`; `split` is `equal` (split evenly) or `custom` (pay your own)

The shared version's cloud storage also has two collections: `log` (activity log) and `picks` (each day's spin result). Every ledger entry also carries the fields `by` (who recorded it), `updatedAt`/`updatedBy`/`history` (edit history) and `deleted`/`deletedBy` (soft delete).

## License

The code is released under the [MIT License](LICENSE).
