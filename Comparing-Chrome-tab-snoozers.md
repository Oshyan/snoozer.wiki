**Page last updated December 5, 2026.** Extension dates, pricing, and features are a snapshot as of that date.

I built Snoozer because I wanted a tab snoozer that worked the way I wanted to use it. The little calendar in the popup is a good example. I can point at “Next week” and see which day it means, or just click the date I have in mind. Someone else might care more about typing “every other Friday” or syncing reminders across computers. There are some interesting options for both.

This is a starting point for comparing recently active Chrome extensions on a few things I care about. It covers a selection of extensions and features. I included projects with a Store update or a default-branch commit in the past year. A recent date alone tells you little about how often a project gets meaningful updates.

### How to Read the Tables

- **Whole-window snooze** means I can put a window away and, when its time comes, get its tabs back together in their own window. Several tools let me snooze *all tabs* with one click, then open them individually alongside whatever I’m working on. The last column spells out which behavior to expect.
- **Recurring** means the schedule produces another wake without having to snooze the page again. Most entries describe tab schedules. Window recurrence is called out where confirmed.
- **Cost** includes known paid options. “Free to install” means the download is free and the availability of paid extras is unverified. “Free from source” describes a local build. Prices shown are in US dollars.
- **Source** links to the extension code where available. “Unverified” means I couldn’t confirm a public source repository. A downloadable Chrome package or a public privacy policy alone doesn't tell you that.
- **Updated** is the release date shown by the Chrome Web Store unless marked *repo*, which means the latest commit on the default branch. Most features come from publisher descriptions or the published code. Rows that say “tested in Chrome” were checked with a real scheduled wake.

### Extensions With a Separate Window at Wake Time

| Extension | Updated | Cost | Source | Recurring snoozes | Whole-window behavior |
|---|---|---|---|---|---|
| [Snoozer](https://github.com/Oshyan/snoozer) | 2026-12-05 (repo) | Free | [MIT](https://github.com/Oshyan/snoozer) | Yes, including windows | Yes. Restores order, pins, groups, and the active tab. Scheduled wakes open in the background by default. |
| [snoozy](https://chromewebstore.google.com/detail/snoozy-configurable-brows/bnpkmapdefnkhifjifhkmnhhjfjpfcan) | 2025-12-18 | Free (optional tips) | Unverified | Yes, including a recurring window opener¹ | Yes. The one-time wake restored the window in order in Chrome. |
| [Snoozz Local](https://chromewebstore.google.com/detail/iklkkmmfjomndbkbjjgfnkgelneafmgh) | 2026-10-26 (repo) | Free | [GPL-3.0](https://github.com/LibertusRex/snoozz-local) | Yes, including windows | Yes. The saved window wakes as a window. |
| [Tab Snoozer, tabsnoozer.com](https://chromewebstore.google.com/detail/tab-snoozer/ieapnagpmopgokjjklbmdmogegdicmfm) | 2026-12-05 | Free up to 25 active snoozes. Optional Pro removes the cap. | Unverified | Daily, weekdays, or chosen weekdays, including windows | Yes. The one-time wake restored the window in order in Chrome. |
| [Hammock](https://chromewebstore.google.com/detail/hammock-save-snooze-tabs/kjdeilghfjccnhipmdeneopliodppoij) | 2026-11-18 | Free (optional tips) | Unverified | No repeating snooze found | Yes with “New window” selected. Save the window, then snooze the saved group. Both destinations tested in Chrome. |
| [Snooze Tabs, CodeRushi](https://chromewebstore.google.com/detail/snooze-tabs/dcgnmgccfgdhakmcaidcfjmmkjngjbih) | 2026-03-03 | Free up to 10 active snoozes. Pro adds repeats. | Unverified | Daily, weekly, monthly (Pro) | Yes with “Open tabs in → New window.” The bulk command captures unpinned pages together. The preference also affects other wakes. |
| [Tabwake](https://chromewebstore.google.com/detail/tabwake-%E2%80%93-snooze-tabs-unt/ognncnckoidncagjieelfdoknhgljmnl) | 2026-11-30 | Free for up to 5 tabs. After 14 days automatic wake requires Pro ($4 once). | Unverified | Daily, weekdays, weekly, monthly (Pro) | Yes. Its wake handler creates a separate window for the saved set. |
| [Snooooze](https://github.com/mtskf/Snooooze) | 2026-12-04 (repo) | Free | [MIT](https://github.com/mtskf/Snooooze) | One-time schedules documented | Yes. The whole-window shortcut saves and restores the tabs as a window. |
| [snoozz, verheyenkoen fork](https://github.com/verheyenkoen/snoozz) | 2026-01-30 (repo) | Free from source | [GPL-3.0](https://github.com/verheyenkoen/snoozz) | Yes | Supports window snoozes. Current Store distribution unverified. |

¹ In a recurring-window test, snoozy kept the original window open and opened a second copy on the first wake. A second scheduled copy didn’t appear during the one-minute-interval test. Its one-time mode closed the original window and brought it back as expected.

### Other Snooze and Scheduling Options

| Extension | Updated | Cost | Source | Recurring snoozes | Whole-window behavior |
|---|---|---|---|---|---|
| [AnySnooze](https://chromewebstore.google.com/detail/anysnooze-snooze-tabs-tab/mebjcmajkcccdjbonefhlbkledilfnjj) | 2026-09-02 | Free, including repeats | Unverified | Yes | Single-tab reminders. |
| [Latr](https://chromewebstore.google.com/detail/latr-tab-snooze-tab-remin/lcceeepfhggkninbfbifkpalkdoinjli) | 2026-12-01 | Free, unlimited reminders and windows. Optional Pro adds extras. | Unverified | Yes, including every N days, ordinal weekdays, and last working day | Saves windows with groups. A scheduled window reminder opens the snapshot for manual restore. |
| [LaterTabs](https://chromewebstore.google.com/detail/latertabs-%E2%80%94-snooze-tabs-s/mbnnofilmojpakkijdeadbiphifhbneb) | 2026-11-04 | Free | [MIT](https://github.com/notcodeio/later-tabs) | One-time schedules | Timed single tabs. A saved stack can be manually restored into a new window. |
| [TabLater](https://chromewebstore.google.com/detail/tablater-snooze-tabs-reop/iacnecepgghiapeopidbgifgimedoioj) | 2026-09-17 | [Free, no paid tier](https://tablater.com/) | Unverified | Daily, weekly, monthly | Individual tabs. |
| [Tab Snooze / PingLater](https://chromewebstore.google.com/detail/tab-snooze-%E2%80%94-save-tabs-se/jmkpdcheabfjagocdananlejcbakaalp) | 2026-11-29 | [Free snoozes and repeats. Optional Pro includes cloud sync.](https://pinglater.app/) | Unverified | Yes, including hourly and custom intervals | Timed tabs wake individually. Saved sessions have a manual new-window action. |
| [Tab Snooze / OneClick Snooze](https://chromewebstore.google.com/detail/tab-snooze-save-tabs-for/einenndmcmenahleifjbnfidggdkhimk) | 2026-10-22 | Free to install | [Code](https://github.com/zaharenok/oneclick-snooze) | One-time presets | Individual tabs. |
| [PauseTab](https://chromewebstore.google.com/detail/pausetab/dgdanonfgilmmpcmidfmipgiefhmpnbd) | 2026-09-14 | Free to install | Unverified | Yes, for tabs | Can capture a whole window. Each URL wakes in an existing window. |
| [Slumber](https://chromewebstore.google.com/detail/slumber/icllbdfacidomdobngbnnolkcgeafgpe) | 2026-08-04 | Free, including repeats | Unverified | Weekdays, weekly, monthly | Bulk capture. Pages wake individually in an existing window. |
| [Dormy](https://chromewebstore.google.com/detail/dormy/kgghmdignchnmbjjakadkdbkcechbnmg) | 2026-11-26 | Free to install | Unverified | Daily, weekly, monthly, custom | Bulk capture. The wake path opens pages without creating a dedicated window for the set. |
| [Tab Snoozer, Eden Apps](https://chromewebstore.google.com/detail/tab-snoozer/ciohooaomfljpbhjecfdjcondkeadode) | 2026-11-14 | Free up to 3 tabs. Optional Pro ($8.99 once). | Unverified | Daily and weekly (Pro) | Pro captures all unpinned tabs. Each URL wakes individually. |
| [Tab Siesta](https://chromewebstore.google.com/detail/tab-siesta/jebkcpgpkndaomjgpenaeioimlhdefhf) | 2026-09-30 | Free to install | Unverified | Opens a site on chosen days | Individual tabs. |
| [Snooze Tab, Ayaan Ahmad](https://chromewebstore.google.com/detail/snooze-tab/pdidepcbjckgdgkicionabphcoihaolo) | 2026-07-11 | Free | Unverified | One-time presets and custom dates | Individual tabs. |
| [TabM8](https://chromewebstore.google.com/detail/tabm8-tab-bookmark-manage/ofgmaejdagngcimpdlncgcklahokihnf) | 2026-08-15 | Free to install, no subscription advertised | Unverified | Unverified | Manually restores a group into the current or a new window. Scheduled destination unverified. |
| [zzzTab](https://chromewebstore.google.com/detail/zzztab/kjmdamekpmcpngceamljliiddndnpabe) | 2026-11-06 | Free to install | Unverified | Yes, including weekday and monthly rules | Advertises returning a tab to its window and group. Whole-window capture and return unverified. |
| [SynapseSave](https://chromewebstore.google.com/detail/synapsesave-snooze-your-t/ckgbfmffecgpbnfnkejklgnfnmmobiph) | 2026-10-04 | Free to install | Unverified | Unverified | Restores native Chrome tab groups with names and colors. Whole-window wake unverified. |
| [Synced Snooze](https://chromewebstore.google.com/detail/synced-snooze/egkjmlcdnndgckkmoecncjmmbkplebpp) | 2026-10-01 | Free to install | Unverified | Daily, chosen days, monthly, yearly, intervals | The window’s pages return as a named tab group. |
| [Tab Snooze Continued](https://chromewebstore.google.com/detail/kgnigbfnfjgpfaiaafcbgdkpalapiinb) | 2026-09-23 | Free (optional donations) | [Code](https://github.com/csandapp/tab-snooze-extension-continued) | Yes | Can snooze all tabs in the window. They wake as individual tabs. |
| [Delayo](https://github.com/allud1t/Delayo) | 2026-08-21 (repo) | Free | [MIT](https://github.com/allud1t/Delayo) | Yes | Can snooze all tabs. The evaluated wake path restores individual tabs. |
| [ChronTab](https://github.com/brylee123/ChronTab) | 2026-10-22 (repo) | Free from source | [MIT](https://github.com/brylee123/ChronTab) | Yes, including intervals, exclusions, and occurrence limits | Individual tabs. Includes a calendar of scheduled wakes. |
| [Tab Nap](https://github.com/mehmeteminakkaya/tab-nap) | 2026-11-18 (repo) | Free | [MIT](https://github.com/mehmeteminakkaya/tab-nap) | One-time schedules documented | Individual tabs. |
| [TabTidy](https://github.com/AslamSDM/tabtidy) | 2026-10-31 (repo) | Free from source | [MIT](https://github.com/AslamSDM/tabtidy) | Unverified | Individual-tab snoozing. |
| [Snoozed Tabs Extension](https://github.com/cory-nava/snoozed-tabs-extension) | 2026-10-29 (repo) | Free from source | [MIT](https://github.com/cory-nava/snoozed-tabs-extension) | Unverified | Individual-tab scheduling. |
| [Chrome Tab Reminder](https://github.com/d-helios/chrome-tab-reminder) | 2026-10-17 (repo) | Free from source | [Code](https://github.com/d-helios/chrome-tab-reminder) | Unverified | Can capture the whole window. The pages wake as tabs. |
| [Tabbatical](https://github.com/zcao334/Tabbatical) | 2026-09-18 (repo) | Free from source | [MIT](https://github.com/zcao334/Tabbatical) | Unverified | Individual-tab scheduling. |
| [Snoozify](https://github.com/pekka-poukamo/snoozify) | 2026-06-15 (repo) | Free from source | [MIT](https://github.com/pekka-poukamo/snoozify) | Unverified | Individual-tab scheduling. |
| [tab-snoozer, rdewolff](https://github.com/rdewolff/tab-snoozer) | 2026-02-19 (repo) | Local install, pricing unverified | [Code](https://github.com/rdewolff/tab-snoozer) | Unverified | Individual-tab scheduling. |
| [tabsnooze-v2](https://github.com/anhndt-bds/tabsnooze-v2) | 2025-12-31 (repo) | Local install, pricing unverified | [Code](https://github.com/anhndt-bds/tabsnooze-v2) | Unverified | Individual-tab scheduling. |

If you use one of these and something has changed, I’d appreciate a [correction](https://github.com/Oshyan/snoozer/issues). A link to the source or a quick description of what happens when the timer actually goes off is especially helpful.
