# Hotel Cancellation and Revenue Risk (Power BI)

![Overview](Overview.png)
![Risk drivers](Risk_Drivers.png)
![Actions](Actions.png)

## Business question
Which bookings are most likely to cancel, how much booked value is involved, and what should the hotel test?

## Data
Hotel Booking Demand datasets (Antonio, de Almeida and Nunes, *Data in Brief* 22, 2019, https://doi.org/10.1016/j.dib.2018.11.126), CC BY 4.0, CSV version from Kaggle.
Two hotels in Portugal (one city, one resort), arrivals July 2015 to August 2017. Values are assumed to be in euros.

## Method
- Power Query cleaning: removed 180 bookings with zero guests and 2 with invalid daily rates (negative, or 5,400). 119,208 bookings remain.
- Star schema: Bookings fact with Date, Hotel, Market Segment and Channel dimensions.
- Booked value = average daily rate x nights. Cancellations include no-shows.

## Findings
| Measure | Result |
|---|---|
| Cancellation rate | 37.1% (City 41.8%, Resort 27.8%) |
| Canceled booked value | EUR 16.7M of EUR 42.7M |
| By lead time | 9.6% (0-7 days) to 67.7% (366+ days) |
| Canceled value from online travel agency bookings | EUR 10.2M |
| Online TA, no deposit, booked 91+ days ahead | 20,701 bookings, 47.8% canceled, EUR 5.5M |

## Recommendations (to test, not proven)
1. Send reconfirmation reminders to Online TA bookings made 91+ days ahead with no deposit.
2. A/B test a small deposit or a tighter free-cancellation window on that group, and track net bookings as well as cancellation rate.
3. Audit how Non Refund deposits are recorded before changing deposit policy.

A 10% reduction in the group's canceled value would be about EUR 550K over the 26 months. This is a scenario, not a forecast.

## Limitations
- Canceled value is not lost revenue: rooms can be resold and some deposits are kept.
- Non Refund bookings show a 99.4% cancellation rate, which is implausible as customer behavior and probably reflects how the data was recorded.
- 31,994 rows are exact duplicates of another row. The data has no booking ID, so they were kept (they may be group bookings). With duplicates removed, the cancellation rate is about 27.5%.
- Special requests and similar fields can change after booking. These are associations, not causes.
- Guest country was excluded because it is often corrected at check-in.

## Tools
Power BI Desktop, Power Query, DAX. Built with AI assistance (Claude).
