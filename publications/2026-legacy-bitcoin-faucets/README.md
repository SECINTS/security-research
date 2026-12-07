# Legacy Bitcoin Faucets in 2026: A Liveness Study of 2,475 Domains

Ben Adam, SECINTS, Vienna, Austria

Measured 20 November 2026. Prices as of 7 December 2026.

**Abstract.** Bitcoin faucets paid visitors small amounts of bitcoin for solving a CAPTCHA, and thousands of them ran between 2014 and 2017. We collected 2,475 faucet domains, mostly from archived 2015 and 2016 directories, and requested every homepage on 20 November 2026. Of these, 1,836 domains (74.2%) no longer respond. Most of the other 639 are parked, for sale, or reused for casino, spam and adult content, and only 33 still serve a faucet page. We reviewed these by hand and found six legacy sites that still run a claim flow, plus one probable case. Fifteen pages from that era are zombies or closure notices: the page is online, but the wallet is empty or the payout service is gone. FreeBitco.in returned HTTP 502, and its users have reported pending withdrawals since August 2025. FaucetPay, the payout wallet of most survivors, sets a minimum of 0.0012 BTC (56 USD at the price of 7 December 2026) for an on-chain bitcoin withdrawal. No high-paying legacy faucet remains.

**Index Terms.** Bitcoin, cryptocurrency faucets, domain reuse, Internet Archive, online fraud, web measurement.

## I. Introduction

In June 2010, Gavin Andresen's Bitcoin faucet gave visitors 5 BTC per day for solving a CAPTCHA. It gave away about 19,700 BTC in total [1], worth about 916 million USD at the price of 7 December 2026 [2].

Thousands of smaller faucets followed between 2014 and 2017. Most paid a few hundred satoshi or less per claim (1 BTC = 100,000,000 satoshi) through shared payout services such as FaucetBox [3].

We wanted to know whether any faucet from that era still pays in 2026, and how much. To find out, we rebuilt the faucet directories of 2015 and 2016 from the Internet Archive and checked every listed domain against the live web.

## II. Background

A faucet pays each claim out of the ad income it earns from the visit. Faucets paid into microwallets, which pooled a user's credits from many faucets and paid out once the balance passed a threshold [4].

This design tied thousands of faucets to a handful of payout services. When a service closed, its faucets stopped paying (Table I). Most surviving faucets in our sample now pay through FaucetPay.

**Table I.** Closures of faucet payout services

| Date | Service | Event | Ref. |
| --- | --- | --- | --- |
| Nov 2014 | Microwallet.org, BitChest.me | Outage at Microwallet.org; BitChest.me stopped dispensing | [4] |
| Jan 2017 | FaucetBox | API off on 19 Dec 2016, service closed on 16 Jan 2017 | [3] |
| Dec 2019 | FaucetHub | Announced on 9 Nov 2019 that it would stop operating as a microwallet; faucet API and altcoin withdrawals ended on 10 Dec 2019 | [5] |
| Feb 2021 | CoinPot | Shutdown announced, ending Moon Bitcoin, BitFun and partner faucets | [6] |
| Aug 2025 | FreeBitco.in | Users report withdrawals stuck as pending | [7] |
| Dec 2025 | FreeBitco.in | Shutdown and withdrawal freeze announced | [8] |

## III. Method

### A. Data Sources

We rebuilt the faucet directories of 2015 and 2016 from the Wayback Machine [9]:

- FaucetBox faucet lists [10] for BTC (March 2015, April 2016, December 2016) and for DOGE, LTC, DASH, PPC and XPM (2015 and 2016), with 1,599 BTC and 844 altcoin domains;
- the Paytoshi faucet list [11] (March 2015 and February 2026), with 41 domains;
- 55 well-known faucet, microwallet and reward sites from 2010 to 2020, added by name.

After removing duplicates, the sample held 2,475 unique domains: 2,421 from the directories and 54 named sites. The FaucetHub list of 2016 to 2019 has no captures in the Wayback Machine, so that era is missing.

### B. Live Check

On 20 November 2026 we requested each homepage with curl, following up to six redirects with a 20-second timeout. We stored the HTML and ran no page scripts.

### C. Classification

A script sorted each response into seven classes: no response, HTTP error, empty page, bot check, parked or for sale, other content, and faucet page. We counted a page as a faucet page when its visible text named a faucet together with claim, satoshi, CAPTCHA or withdrawal terms.

### D. Manual Review

We read the 33 faucet pages, the 54 named sites and every other page that mentioned faucet terms. For pages behind a bot check we read the latest Wayback Machine capture instead. For each faucet we recorded the payout service, the displayed balance and the advertised reward. We did not register, claim or withdraw.

## IV. Results

Of 2,475 domains, 1,836 (74.2%) no longer respond and 33 (1.3%) still serve a faucet page (Fig. 1). Of the other 606 domains that respond, 173 now host other content such as casinos, blogs or spam, and 60 are parked or for sale. Another 61 sit behind a bot check, and 40 of those forward to a domain sales page.

![Fig. 1. Response of 2,475 legacy faucet domains on 20 November 2026](fig1-response-classes.svg)

**Fig. 1.** Response of 2,475 legacy faucet domains on 20 November 2026.

The remaining 312 domains return an HTTP error or an empty page. All 100 faucets hosted on the FaucetFly platform in our sample return HTTP 500.

### A. Well-Known Faucets

None of the well-known faucets and microwallets of the era still pays as before (Table II). The first archived date comes from the Wayback Machine [9].

**Table II.** Well-known faucets and microwallets on 20 November 2026

| Site | First archived | Observed |
| --- | --- | --- |
| FreeBitco.in | Nov 2012 | HTTP 502; withdrawals frozen since 2025 [7], [8] |
| ePay.info | Nov 2012 | for sale |
| BTCClicks | Apr 2013 | HTTP 522, origin server offline |
| Land of Bitcoin | May 2013 | parked |
| Microwallet.org | Nov 2013 | redirects to a spam site |
| QoinPro | Feb 2014 | page states the service is discontinued |
| Bitcoinker | May 2014 | HTTP 500, database error |
| Moon Bitcoin | Jul 2014 | no response after CoinPot closed [6] |
| SatoshiQuiz | Jan 2015 | casino site |
| FaucetBox | Feb 2015 | domain reused |
| Paytoshi | Mar 2015 | online, homepage carries casino links |
| BitFun | Feb 2017 | parked after CoinPot closed [6] |

The original Bitcoin faucet at freebitcoins.appspot.com returns HTTP 404.

### B. Zombie Faucets

Fifteen faucet pages from 2015 and 2016 are still online but cannot pay. Cobra's Faucet (cobrashome.de) advertises 50 to 300 satoshi every 120 minutes and shows a balance of 9 satoshi. Two faucets on a Czech free host show 17 satoshi, and one of them reads "FAUCET DISABLED".

Others still name FaucetBox as their payout service, or show a closure notice from 2018 or 2024. Several now carry links to casino sites for search ranking. The scripts in this group advertise 1 to 1,000 satoshi per claim, and one advertises jackpots of 10,000.

### C. Legacy Sites Still Running

Six legacy sites still run a claim flow, and a seventh probably does (Table III). We did not test their payouts.

**Table III.** Legacy sites that still run a claim flow

| Site | First seen | Pays via | Observed |
| --- | --- | --- | --- |
| freebitcoin.io | Jul 2014 | site balance | Hourly roll, prizes "up to 300 USD", 943,699 registered users stated |
| bitcoinaliens.com | Aug 2014 | own apps, BCH and LTC | Web faucet replaced by phone apps; site states more than 1,000,000 USD paid since 2018 [12] |
| freecoin.in.ua | Jan 2015 | FaucetPay | DOGE and BNB faucet |
| yannik.biz | Aug 2015 | site balance | Offer wall and paid-to-click platform |
| monsterfaucet.com | Nov 2015 | FaucetPay, Cwallet | Browser game: ads and tasks earn energy, energy earns in-game MONS |
| free-doge.com | Jan 2016 | site balance | Same template as freebitcoin.io |
| bagi.co.in | Aug 2016 | FaucetPay | Multi-coin faucet; behind a bot check, last archived June 2024 |

Sites launched after 2017, such as Cointiply, FireFaucet and FaucetPay itself, were online and fall outside this study.

### D. Revivals

There have been two public attempts to revive the original faucet. Charlie Shrem launched 21million.com in May 2025 with zero BTC available [13]. Block announced a faucet at btc.day for 6 April 2026 [14], and on 20 November 2026 its page read "the faucet is dry" [15].

## V. Discussion

### A. Why No Generous Faucet Survives

A reward set in satoshi grows in value with the bitcoin price, while the ad income behind each claim does not. At 46,478 USD per BTC [2], the 1,000-satoshi top reward of a 2015 script is worth 0.46 USD. Operators who kept old reward levels ran dry, which matches the empty balances in Section IV-B.

### B. Payout Friction

FaucetPay, the payout service of most survivors in our sample, sets a minimum of 0.0012 BTC for an on-chain bitcoin withdrawal and charges 0.00001 BTC per withdrawal [16]. That minimum equals 56 USD. A user who collects 500 satoshi per day, a generous rate for this sample, needs 240 days to reach it. The Litecoin minimum is 0.002 LTC [16], so small balances tend to leave as altcoins.

### C. Risks for Users

Old faucet links in forums and lists now lead to parked pages, casino sites and spam. One former microwallet in our sample redirects to a spam domain, and one former faucet forwards to adult content. From a security view we advise:

1. Never send a deposit to unlock a withdrawal.
2. Do not install auto-claim tools or browser extensions offered by faucets.
3. Open faucet sites in a separate browser profile with no saved logins.
4. Treat "free bitcoin" offers on onion services, such as doublers or wallets with balances for sale, as fraud. Advertising networks do not serve onion sites, so a darknet faucet has no income to pay from.

## VI. Limitations

We measured on one day, so a site that was down on 20 November 2026 counts as gone. We fetched homepages without running scripts, so some of the 156 empty pages may be live apps that render in the browser.

We read 61 pages behind bot checks only through archived captures. We did not claim or withdraw, so payout status rests on page content and third-party reports. The sample covers only directories the Wayback Machine archived, and FaucetHub's list is not among them.

## VII. Conclusion

Of 2,475 faucet domains from 2015 and 2016, 74.2% are gone and 1.3% still show a faucet page. Six legacy sites, plus one probable, still run a claim flow, and their rewards are small enough that a bitcoin withdrawal from FaucetPay takes months. A yearly repeat of this check, extended to the FaucetPay lists from 2019 onward, would show how fast the current generation decays.

## References

[1] S. Bourgi, "Reddit reminisces defunct 'Bitcoin faucet' website that gave away 19,700 BTC for free," *Cointelegraph*, Apr. 11, 2021. [Online]. Available: <https://cointelegraph.com/news/reddit-reminisces-defunct-bitcoin-faucet-website-that-gave-away-19-700-btc-for-free>

[2] "Current price of Bitcoin for Dec. 7, 2026," *Fortune*, Dec. 7, 2026. [Online]. Available: <https://fortune.com/article/price-of-bitcoin-12-07-2026/>

[3] AlternativeTo, "FaucetBOX." Accessed: Nov. 20, 2026. [Online]. Available: <https://alternativeto.net/software/faucetbox/about>

[4] J. McCormick, "Are Bitcoin faucets in trouble?" *Bitcoin Magazine*, Nov. 12, 2014. [Online]. Available: <https://bitcoinmagazine.com/technical/bitcoin-faucets-in-trouble-1415816292>

[5] demonicsheikh, "Faucethub.io is closing down! End of Faucethub.io," *Annoying Solutions* (blog), Nov. 10, 2019, reproducing the operator's announcement of Nov. 9, 2019. [Online]. Available: <https://annoyingsolutions.blogspot.com/2019/11/faucethubio-is-closing-down-end-of-faucethub.html>

[6] "Is BitFun any fun in 2021? What to know about BitFun before signing-in," *CoinSpectator* (from DailyCoin), Feb. 3, 2021. [Online]. Available: <https://coinspectator.com/other/2021/02/03/is-bitfun-any-fun-in-2021-what-to-know-about-bitfun-before-signing-in/>

[7] C. Kohler, "The fall of FreeBitco.in," *The Bitcoin Manual*, Dec. 19, 2025. [Online]. Available: <https://thebitcoinmanual.com/articles/the-fall-of-freebitco-in/>

[8] Samson, "FreeBitco.in announces shutdown and withdrawal freeze," *Cointiply Blog*, Dec. 23, 2025. [Online]. Available: <https://cointiply.com/blog/freebitco-in-announces-shutdown-withdrawal-freeze/>

[9] Internet Archive, "Wayback Machine." Accessed: Nov. 20, 2026. [Online]. Available: <https://web.archive.org/>

[10] FaucetBOX.com, "Faucets list," archived Mar. 17, 2015, Apr. 15, 2016 and Dec. 3, 2016. [Online]. Available: <https://web.archive.org/web/20160415121913/https://faucetbox.com/en/list/BTC>

[11] Paytoshi, "Bitcoin faucets," archived Mar. 17, 2015 and Feb. 15, 2026. [Online]. Available: <https://web.archive.org/web/20150317173252/https://paytoshi.org/faucets>

[12] Bitcoin Aliens, homepage. Accessed: Nov. 20, 2026. [Online]. Available: <https://bitcoinaliens.com/>

[13] J. A. Lanz, "New Bitcoin faucet launches, but there are no free coins yet," *Decrypt*, May 6, 2025. [Online]. Available: <https://decrypt.co/317988/charlie-shrem-launches-new-bitcoin-faucet-no-free-coins-yet>

[14] B. Mary, "Bitcoin faucet revival: Block confirms April 6 launch date," *Blockonomi*, Apr. 4, 2026. [Online]. Available: <https://blockonomi.com/bitcoin-faucet-revival-block-confirms-april-6-launch-date/>

[15] Block, "Bitcoin Day," btc.day. Accessed: Nov. 20, 2026. [Online]. Available: <https://btc.day/>

[16] FaucetPay, "Withdrawal fees & minimums." Accessed: Nov. 20, 2026. [Online]. Available: <https://faucetpay.io/fees>
