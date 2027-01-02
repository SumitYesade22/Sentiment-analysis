# Labelling rules

You are given a product type and one review. Give a label for each aspect and one overall label. Use only what the review says. The star rating is not shown.

## Labels

| Label | Meaning | Battery example |
|---|---|---|
| 0 | The aspect is not mentioned | "Arrived on time." |
| 1 | Negative | "The battery dies in two hours." |
| 2 | Neutral, or good and bad together | "Battery is okay, nothing great." |
| 3 | Positive | "The battery lasts all day." |
| -100 | The aspect does not apply to this product type | camera on headphones |

The overall label is 1, 2 or 3. It is never 0.

## Aspects

| Aspect | What it covers | Applies to |
|---|---|---|
| battery | Battery life, charging, charger or charging case power | all types |
| build_durability | Materials, sturdiness, breaking, stopping working, water resistance | all types |
| price_value | Price, value for money, worth buying for the cost | all types |
| connectivity | Bluetooth, Wi-Fi, SIM, carrier, pairing, dropped connection, app syncing | all types |
| ease_of_use | Setup, controls, buttons, menus, instructions | all types |
| service_returns | Seller, customer service, warranty, refund or replacement process, condition as delivered, packaging | all types |
| sound | Sound quality, volume, bass, noise cancellation | headphones, speakers |
| comfort | Comfort and fit on the ear or wrist | headphones, smartwatches |
| display | Screen size, clarity, brightness, touch response | smartphones, smartwatches, tablets |
| camera | Photos and video | smartphones, tablets |
| performance | Speed, lag, freezing, crashing, memory | smartphones, tablets |
| tracking_accuracy | Steps, heart rate, sleep, GPS and other readings | smartwatches |
| mic_calls | Microphone and call quality | headphones, smartphones, speakers |

## Rules

1. **Label only what is said.** "Great product" gives overall 3 and every aspect 0. Do not guess that sound was good.
2. **Sarcasm gets the real meaning.** "Great, it died after a week" gives build_durability 1 and overall 1.
3. **Good and bad in one aspect is 2.** "Bass is strong but vocals are muddy" gives sound 2.
4. **Faint praise is 2.** "Okay", "average", "decent for now" give 2. "Good" gives 3.
5. **One sentence can set several aspects.** "Great sound for the price" gives sound 3 and price_value 3.
6. **Price needs a judgement.** "I paid 20 dollars" is 0. "Too expensive for what it does" is 1.
7. **"Stopped working" is build_durability 1.** If only the battery stopped holding charge, it is battery 1.
8. **A return alone is not a service complaint.** "I returned it" sets overall 1 and service_returns 0. Label service_returns only when the review judges the seller, the refund or replacement process, the warranty, or the state it arrived in.
9. **Judge the reviewed product.** Comments about an old or a competing product do not count.
10. **Expectations and other people count as the reviewer's view** when the reviewer reports them about this product: "My son says the mic is awful" gives mic_calls 1.
11. **Overall is the reviewer's verdict on the purchase**, not the average of the aspects. If there is no clear verdict and there are both good and bad points, use 2.
12. **"It works" is not an aspect.** "Works great", "no problems" or "does the job" alone give 0. Lasting over a stated time, or surviving a drop or water, is build_durability 3. "Well made" or "poor quality" about the product is build_durability.
13. **Looks, colour and style are not an aspect.** "So pretty" is 0.
14. **Condition on arrival is service_returns.** Scratches, dents, signs of use and missing or wrong parts, including a missing charger, belong here. A product that does not work at all on arrival is build_durability 1.
15. **A good buy or a good deal is price_value 3.** "Would buy again" or "I recommend it" alone is 0.
16. **Easy or hard pairing sets two aspects**, connectivity and ease_of_use.

## Reasons

For every aspect labelled 1, 2 or 3, also give the reason words.

- Copy 2 to 6 words that stand together in the review, exactly as written, including spelling mistakes. One word is allowed when the review says no more.
- Pick the words that show why the label was given, such as "broke in a month".
- Give no reason for 0, -100 or the overall label.
