# Pre-Q-Day Watch

A daily web tracker by the SPIES Lab, Texas A&M University, for the post-quantum transition. Pre-Q-Day is 2 December 2026, when the U.S. National Security Agency (NSA) urged an immediate move to post-quantum cryptography after reports of AI-assisted advances in cryptanalysis; we see it as a precursor to Q-Day, the day on which quantum computers break classical cryptography.

**Live page: https://spies-at-tamu.github.io/pre-q-day-watch/**

Which websites will Chrome stop trusting on 15 March 2027? Every day we check about 15,000 websites, the Tranco top 10,000 and every .edu, .gov and .mil domain in the Tranco top million, for post-quantum key exchange (X25519MLKEM768) and for P-256 keys in their certificate chains. Chrome plans to stop trusting certificate chains with a P-256 CA key on 15 March 2027.

<!-- latest -->Latest scan, 18 December 2026: **3,132 of 13,121 sites** (23.9%) still chain to a P-256 CA key, 85 days before the cutoff; 68.1% use post-quantum key exchange. Among .gov and .mil sites 20.6% chain to a P-256 CA key, among .edu sites 19.3%.<!-- /latest -->

## Follow the tracker

- Weekly summary by email: watch the releases of [pre-q-day-watch-updates](https://github.com/spies-at-tamu/pre-q-day-watch-updates) (Watch, Custom, Releases), or read them as a [feed](https://github.com/spies-at-tamu/pre-q-day-watch-updates/releases.atom).
- Daily changes as an [Atom feed](https://spies-at-tamu.github.io/pre-q-day-watch/feed.xml), key dates as a [calendar file](https://spies-at-tamu.github.io/pre-q-day-watch/dates.ics).
- [Ask us to follow your site](https://github.com/spies-at-tamu/pre-q-day-watch-updates/issues/new?template=request-site.yml) every day.
- Put the countdown on your own page with the [widget](https://spies-at-tamu.github.io/pre-q-day-watch/widget.html) (the embed code is under [How we measure](https://spies-at-tamu.github.io/pre-q-day-watch/#method)).

Reporters: see [For press](https://spies-at-tamu.github.io/pre-q-day-watch/#press) for a sentence with the latest numbers and the credit line. How we measure and what the scan does not show: [Method](https://spies-at-tamu.github.io/pre-q-day-watch/#method), [Limits](https://spies-at-tamu.github.io/pre-q-day-watch/#limits).

This repository holds the page as published today. It is replaced with each day's scan, so it always has one commit.

Mengxiao Wang and Nitesh Saxena, [SPIES Lab](https://spies.engr.tamu.edu/), Texas A&M University. © 2026.
