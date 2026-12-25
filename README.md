![Jaswanth Kommoju · Frontend and Django developer · 99 to 27 SQL queries in a local Medicine-Timing benchmark](./assets/profile.svg)

**[Portfolio](https://jaswanth1704.vercel.app/)**　 / 　**[LinkedIn](https://linkedin.com/in/jaswanth1704)**　 / 　**[Try Medicine-Timing](https://medicine-timing.onrender.com/)**

I build web apps for everyday healthcare tasks. My favorite part is following a click from the interface to the database and finding work the app can skip.

## Behind one click

In [**Medicine-Timing**](https://github.com/jaswanth170417-hash/Medicine-Timing), saving one medicine with 12 reminder times used to take **99 SQL queries**. I brought that down to **27** in a local test.

The dashboard had a different problem. It needed daily, weekly and monthly totals. I grouped the counts by date in SQL so the dashboard could reuse the same results. The mobile app can now request all three periods in one call.

| What the user does | SQL queries before | After |
| :--- | ---: | ---: |
| Save a medicine with 12 reminder times | 99 | **27** |
| Check daily, weekly and monthly totals via the API | 12 | **4** |
| Open the dashboard with five upcoming reminders | 14 | **9** |

[Read the performance audit](https://github.com/jaswanth170417-hash/Medicine-Timing/blob/main/documentation/performance-audit.md) · Measured with Django’s test client and in-memory SQLite. Production results may differ.

## Explore my work

### [Medicine-Timing ↗](https://github.com/jaswanth170417-hash/Medicine-Timing)

See today’s reminders, track doses and check upcoming appointments in one dashboard.

[Live app](https://medicine-timing.onrender.com/) · [API guide](https://github.com/jaswanth170417-hash/Medicine-Timing/blob/main/documentation/MedTime.md) · [Source code](https://github.com/jaswanth170417-hash/Medicine-Timing)

### [Blood Donor Finder ↗](https://github.com/jaswanth170417-hash/Blood-Donor-Finder)

Search by blood group and location to narrow the donor list, then submit a donation request.

[Source code and setup](https://github.com/jaswanth170417-hash/Blood-Donor-Finder#readme)

## Tools I use

**Interface**　 HTML · CSS · JavaScript  
**Backend**　 Python · Django · REST APIs  
**Data**　 PostgreSQL · SQLite · Supabase

---

**Get in touch**　 [Message me on LinkedIn](https://linkedin.com/in/jaswanth1704) or [visit my portfolio](https://jaswanth1704.vercel.app/).
