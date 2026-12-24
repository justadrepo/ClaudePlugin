# Market and industry defaults

Starting points for the brief. The user's own answer always wins, and anything you take from here gets labeled as a default in the plan.

## By industry

If the industry is broad, ask which part of it (for example new cars, used cars, rental or servicing), because the form and the hero depend on it.

| Industry | Usual goal | Qualifying field | Hero image | Supporting images |
| --- | --- | --- | --- | --- |
| E-commerce, D2C | Direct sale or lead | Product of interest | Product shot | 3 to 6 product, 2 in use |
| Real estate | Lead | Property type or budget range | Exterior | 4 to 8 interior, floor plan, location |
| Automotive | Lead or booking (test drive) | Model of interest | Vehicle, front three-quarter | Interior, side, rear, showroom |
| SaaS, software | Sign-up or lead (demo) | Company size or role | Product screenshot | 2 to 3 feature screens, real client logos |
| Healthcare, clinics | Booking | Service of interest | Clinic or doctor | Team, rooms, accreditation |
| Education, courses | Lead or sign-up | Course or level | Instructor or class | Curriculum, campus |
| Food and beverage | Booking or chat | Number of guests | Signature dish | 4 to 6 dishes, interior |
| Travel, hospitality | Booking or lead | Travel dates, guests | Destination or room | Rooms, activities |
| Financial services | Lead | Product of interest | People or product, calm | Licence, app screens |
| Beauty, personal care | Booking or direct sale | Treatment or product | Product or salon | 2 to 4 product, founder |
| Fashion | Direct sale | None | Model wearing the key piece | 4 to 8 product |
| Fitness, wellness | Booking or lead (trial) | Goal or preferred time | Trainer with a client | 3 to 5 facility |
| Home services | Lead or phone call | Service needed, area | Team at work | Finished jobs, vehicles |
| B2B, professional services | Lead | Company name | Team or outcome | Real client logos, credentials |
| Events, tickets | Direct sale or sign-up | Number of tickets | Last event or speaker | Line-up, venue |
| Non-profit | Donation or sign-up | None | People or cause, with consent | Work in progress |
| App | App install | None | Phone showing the app | 3 to 5 screens |

Notes:

- **Health:** ask for the service, never symptoms or conditions. Don't name a treatment in event parameters.
- **Finance:** show the licence or registration the user gives you, and the risk wording their regulator requires. Don't ask for income or id numbers in the form.
- **Real estate:** many markets require a permit or licence number on the ad and the page. Ask for it.
- **B2B:** ask for a work email in the label rather than blocking free email domains.
- **Several products in a direct sale:** show at least three.

## Style

| Style | Fits | Look | Headline font stack |
| --- | --- | --- | --- |
| Premium | Luxury, beauty, jewelry, high-end property | Dark or ivory, one metallic accent, lots of space | Georgia, "Times New Roman", serif |
| Clean modern | SaaS, B2B, professional services | White, one accent, generous spacing | system-ui, "Segoe UI", Roboto, sans-serif |
| Bold | Flash sales, fitness, events | Strong color blocks, very large headline | "Arial Black", system-ui, sans-serif |
| Trustworthy | Finance, legal, healthcare, insurance | Navy or teal, structured grid, quiet | system-ui, "Segoe UI", Roboto, sans-serif |
| Warm | Food, hospitality, family, non-profit | Earth tones, rounded shapes, photo-led | Georgia, serif, or a rounded system font |
| Playful | Kids, gaming, youth, education | Bright colors, uneven layout, simple shapes | ui-rounded, system-ui, sans-serif |
| Editorial | Fashion, lifestyle, art | Magazine grid, image-led, few words | Didot, Georgia, serif |

- Editorial needs three or more strong images. With one, choose another style.
- Premium with a low price sends a mixed message. Say so and suggest clean modern.

**Fonts by script.** Name fonts that support the script and end with a generic family. Latin display fonts have no Arabic, Hebrew or Asian characters.

| Script | Body stack |
| --- | --- |
| Arabic, Persian | "Noto Sans Arabic", "Geeza Pro", "Segoe UI", Tahoma, sans-serif |
| Urdu | "Noto Nastaliq Urdu", "Noto Sans Arabic", "Segoe UI", Tahoma, sans-serif |
| Hebrew | "Noto Sans Hebrew", "Arial Hebrew", "Segoe UI", Arial, sans-serif |
| Japanese | "Noto Sans JP", "Hiragino Sans", "Yu Gothic", Meiryo, sans-serif |
| Korean | "Noto Sans KR", "Apple SD Gothic Neo", "Malgun Gothic", sans-serif |
| Simplified Chinese | "Noto Sans SC", "PingFang SC", "Microsoft YaHei", sans-serif |
| Traditional Chinese | "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif |
| Thai | "Noto Sans Thai", Thonburi, "Leelawadee UI", sans-serif |
| Hindi | "Noto Sans Devanagari", "Kohinoor Devanagari", "Nirmala UI", sans-serif |

These use fonts already on the device, so nothing is downloaded. If the brand has its own font and a licence to embed it, inline a subset.

Script rules:

- No letter-spacing, uppercase or italics on Arabic, Persian or Urdu. Letter-spacing breaks the joined letters. Use a line height of about 1.7, and more for Urdu in Nastaliq.
- Japanese, Chinese and Thai don't put spaces between words, so check where headlines break and set the breaks yourself.
- Check overlaid hero text again after mirroring. A photo composed for text on the left may need the text moved or a separate crop. Don't flip photos that contain people, products or writing.

## Chat channel by market

| Market | Offer first | How strongly |
| --- | --- | --- |
| Gulf, Levant, Egypt, North Africa | WhatsApp | Expected |
| Latin America | WhatsApp | Expected |
| India, Pakistan, Bangladesh | WhatsApp | Expected |
| Sub-Saharan Africa | WhatsApp | Expected |
| Indonesia, Malaysia, Singapore | WhatsApp | Expected |
| Spain, Italy, Germany, Netherlands | WhatsApp | Suggest |
| Philippines, Vietnam | Ask: Messenger, Zalo or WhatsApp by audience | Suggest |
| UK, France, Nordics, Oceania | Phone first, WhatsApp or SMS optional | Light |
| US, Canada | Phone first, SMS optional | Light |
| Japan, Thailand, Taiwan | LINE | Expected |
| Hong Kong | WhatsApp | Expected |
| Korea | KakaoTalk | Expected |
| Mainland China | WeChat | Expected |
| Several regions | WhatsApp | Suggest |

How each one links:

- **WhatsApp:** the official click-to-chat link, with the number as digits only (country code, no plus sign) and a `text` parameter holding the URL-encoded message.
- **LINE, KakaoTalk, Telegram, Messenger, Zalo:** ask the user to paste the official link from their business account. Don't build it from a guess at their id.
- **WeChat:** no dependable web link. Show the QR code image the user supplies and the id with a copy button.
- **SMS:** an `sms:` link with the full number.
- **Phone:** a `tel:` link with the full number, displayed in local format.

Write the prefilled message in the page's language, with the offer in it: "Hi, I'd like to know more about the free consultation". Business hours next to the button help if the user gives them.

Mainland China blocks Meta, Google, Snapchat and WhatsApp, and overseas-hosted pages can be slow there. If it's the target market, tell the user before building, because those trackers and buttons won't work for visitors.

## Formats

| Item | Rule |
| --- | --- |
| Currency | The one the user sells in, written the local way. Ask if they sell in several. Never convert prices yourself |
| Dates | Day first in most countries, month first in the US, year first in Japan, Korea and China. Writing the month as a word avoids confusion |
| Weekend and hours | Take opening days from the user. Weekends differ between countries |
| Numerals | Follow the brand's existing pages for Arabic. Western digits are the safe default for prices and phones |
| Phone field | Default country is the main target country, never the US by habit |
| Address | Only if something is delivered. ZIP in the US, postcode in the UK, prefecture in Japan, emirate and area in the UAE |
| Names | One full-name field works everywhere. Don't require a separate surname |
| Payment | Show only methods the user accepts: cash on delivery, local wallets, installments, cards |

For a page serving several countries, pick the country with the most budget as the default, list the others first in the phone selector, and apply the strictest consent mode of the group.
