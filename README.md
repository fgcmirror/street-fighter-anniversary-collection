# Street Fighter Anniversary Collection

Mirror of [http://ww2.capcom.com/sfac/](http://ww2.capcom.com/sfac/), preserved as part of the [fgcmirror](https://github.com/fgcmirror) project.

Live at <https://street-fighter-anniversary-collection.fgcmirror.com>.

## Source

- **Category**: Official game site
- **Original URL**: <http://ww2.capcom.com/sfac/>
- **Original host**: `ww2.capcom.com`
- **Captured at**: 2026-05-05T09:47:30.165764Z
- **Tool**: `wget`

### Scope

Flash-only site: a 986KB main_interface.swf drives the entire UI atop a thin HTML wrapper. Capcom mirrored the site at two hostnames — ww2.capcom.com (publisher mirror, used as primary) and www.capcom.com (canonical host). The Internet Archive crawled the HTML wrapper from ww2 but never indexed the art/, screenshots/, facts/ or full wallpapers/ directories there; everything dynamically loaded by the SWF (10 illustrations, 16 screenshots, 4 trivia text files, 800px wallpapers, the gameplay trailer) was sourced from www.capcom.com captures (2011-2019) and merged into the same paths. The Xbox manual (originally on images.capcom.com) and the two mini-games (originally on the SF controller promo site streetfightercontroller.com) were also recovered from the Wayback Machine and re-hosted locally under manual/ and games/ so the corresponding popups still work. Ruffle is vendored under system/ruffle/ so all three SWFs (main UI + two mini-games) play in modern browsers without Flash; embedded media extracted from the SWFs for archival browsing lives under _assets/.

## Snapshots used

- **Primary snapshot**: `20061105105357` (2006-11-05 10:53 UTC) — [Wayback](https://web.archive.org/web/20061105105357id_/http://ww2.capcom.com/sfac/)
- **Complementary snapshots** (used to fill missing assets):
  - `20040528071503` (2004-05-28 07:15 UTC) — 1 asset(s)
  - `20040528071947` (2004-05-28 07:19 UTC) — 1 asset(s)
  - `20040529044750` (2004-05-29 04:47 UTC) — 1 asset(s)
  - `20040612165939` (2004-06-12 16:59 UTC) — 1 asset(s)
  - `20051103065221` (2005-11-03 06:52 UTC) — 1 asset(s)
  - `20060306160047` (2006-03-06 16:00 UTC) — 1 asset(s)
  - `20060504045657` (2006-05-04 04:56 UTC) — 1 asset(s)
  - `20060613090935` (2006-06-13 09:09 UTC) — 1 asset(s)
  - `20060615023301` (2006-06-15 02:33 UTC) — 1 asset(s)
  - `20060622025135` (2006-06-22 02:51 UTC) — 1 asset(s)
  - `20060903032439` (2006-09-03 03:24 UTC) — 1 asset(s)
  - `20060903032538` (2006-09-03 03:25 UTC) — 1 asset(s)
  - `20060903032624` (2006-09-03 03:26 UTC) — 1 asset(s)
  - `20110810011303` (2011-08-10 01:13 UTC) — 1 asset(s)
  - `20110810011805` (2011-08-10 01:18 UTC) — 1 asset(s)
  - `20110810011914` (2011-08-10 01:19 UTC) — 1 asset(s)
  - `20190723172008` (2019-07-23 17:20 UTC) — 1 asset(s)
  - `20190723172036` (2019-07-23 17:20 UTC) — 1 asset(s)
  - `20190723172132` (2019-07-23 17:21 UTC) — 1 asset(s)

## Notes

_None._

## Contributing

Found a missing asset or better version?

Feel free to open a PR.
