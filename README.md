# Case Study: Why Do Hotel Bookings Get Cancelled?

**Summary:** 37.1% of 119,208 cleaned bookings were cancelled, and the rate rises with how far ahead the booking was made.
Recommendation: reconfirm long-lead bookings first, and measure whether cancellations fall.

**[Live dashboard](https://[username].github.io/[repo]/)** | **[Notebook](analysis.ipynb)**

![Lead time](chart.png)

## Problem
Cancellations leave rooms empty and make planning hard. Which bookings are most at risk?

## Data
Public hotel booking demand data (Antonio, Almeida and Nunes, Data in Brief, 2019) from TidyTuesday: a city hotel and a resort hotel in Portugal, July 2015 to August 2017.

## Approach
1. Loaded 119,390 rows.
2. Removed 182 rows with no guests or an impossible daily rate.
3. Compared cancellation rates by hotel, lead time and market segment.
4. Built an interactive dashboard.

## Findings
| Finding | Number |
|---|---|
| City Hotel vs Resort Hotel | 41.8% vs 27.8% |
| Booked 0 to 7 days ahead vs over 180 days | 9.6% vs 57.0% |
| Groups vs Direct bookings | 61.1% vs 15.4% |

## Recommendations
1. Reconfirm bookings made more than 90 days ahead.
2. Review group booking terms.
3. Check how non-refundable bookings are recorded, as almost all show as cancelled.

## Limitations
These are associations, not causes. The data is old and covers two hotels. It has no booking ID; removing identical rows lowers the cancellation rate to 27.5%, so that choice matters.

## Next time
Build a prediction model using only information known at booking time.
