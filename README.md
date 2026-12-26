# Awesome Chinese Metaphysics [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of tools, libraries, and resources related to Chinese metaphysics systems — including 六爻 (Liu Yao) and the I Ching (易经), 紫微斗数 (Zi Wei Dou Shu), 八字 (BaZi), 奇门遁甲 (Qi Men Dun Jia), 大六壬 (Da Liu Ren), 风水 (Feng Shui), and the Chinese calendar (农历/节气).

Read this in: [中文](README_CN.md)

## Contents

- [六爻 / 易经 (Liu Yao / I Ching)](#六爻--易经-liu-yao--i-ching)
- [紫微斗数 (Zi Wei Dou Shu)](#紫微斗数-zi-wei-dou-shu)
- [八字 (BaZi)](#八字-bazi)
- [铁板神数 (Tieban Shenshu)](#铁板神数-tieban-shenshu)
- [奇门遁甲 (Qi Men Dun Jia)](#奇门遁甲-qi-men-dun-jia)
- [大六壬 (Da Liu Ren)](#大六壬-da-liu-ren)
- [风水 (Feng Shui)](#风水-feng-shui)
- [农历/节气 (Chinese Calendar)](#农历节气-chinese-calendar)
- [Learning Resources](#learning-resources)

---

## 六爻 / 易经 (Liu Yao / I Ching)

Liu Yao is a classical Chinese divination method based on the I Ching (易经), using six lines (yao) derived from coin or yarrow-stalk casting to form hexagrams. This section also covers general I Ching and Meihua Yishu (梅花易数) tools.

- [divination-liuyao](https://github.com/SmallTeddyGames/divination-liuyao) - TypeScript library for Liu Yao (六爻) hexagram casting and interpretation based on the I Ching.
- [iching](https://github.com/chengjun/iching) - Python package reproducing I Ching divination via the yarrow-stalk (蓍草) method.
- [ichingpy](https://github.com/JinyangWang27/ichingpy) - Python library for Liu Yao (六爻) divination, with hexagram generation and interpretation.
- [meihua-yishu](https://github.com/muyen/meihua-yishu) - Python scripts and AI-assistant skill for Meihua Yishu (梅花易数) casting from time or numbers.

## 紫微斗数 (Zi Wei Dou Shu)

Zi Wei Dou Shu is a form of Chinese astrology that maps a birth chart onto a 12-palace grid using the positions of stars and the Purple Star (紫微星).

- [dart_iztro](https://github.com/EdwinXiang/dart_iztro) - Dart/Flutter library for Zi Wei Dou Shu (紫微斗数) and BaZi charts, with true solar time support.
- [fortel-ziweidoushu](https://github.com/airicyu/fortel-ziweidoushu) - JavaScript/TypeScript library for Zi Wei Dou Shu (紫微斗数) charts in the Zhong Zhou school (中州派) style.
- [iYarrow](https://iyarrow.xyz) - Web app for Zi Wei Dou Shu (紫微斗数) natal charts and I Ching casting, with a free reading tier.
- [iztro](https://github.com/sylarlong/iztro) - TypeScript library for Zi Wei Dou Shu (紫微斗数) charts with palace, star, and luck-cycle data.
- [py-iztro](https://github.com/x-haose/py-iztro) - API-compatible Python port of iztro for Zi Wei Dou Shu (紫微斗数) chart generation.
- [ziwei-chart-calculator](https://github.com/kcy1989/ziwei-chart-calculator) - WordPress plugin for interactive Zi Wei Dou Shu (紫微斗数) charts in the Zhong Zhou school (中州派) style.

## 八字 (BaZi)

BaZi (八字, "Eight Characters") is a Chinese astrological system that derives a four-pillar chart from a person's birth year, month, day, and hour using the Heavenly Stems (天干) and Earthly Branches (地支).

- [bazi](https://github.com/china-testing/bazi) - Python BaZi (八字) chart software with clash and combination analysis, plus matchmaking.
- [bazi-api](https://github.com/shiya-elemarth/bazi-api) - BaZi (八字) calculation API built on lunar-javascript, returning structured chart data.
- [bazi-calculator-by-alvamind](https://github.com/alvamind/bazi-calculator-by-alvamind) - TypeScript BaZi (八字) calculator for Node.js with Five Elements and Day Master analysis.
- [bazi-mcp](https://github.com/cantian-ai/bazi-mcp) - Model Context Protocol server that returns BaZi (八字) chart data for use in AI assistants.
- [bazica](https://github.com/tommitoan/bazica) - Go package that converts solar dates into BaZi (八字) four-pillar charts.
- [mingli-lab](https://github.com/zhuyep/mingli-lab) - Local-first BaZi (八字) web app (天机簿) that compares charts across the 23:00/00:00 day boundary.
- [mystilight-8char](https://github.com/mystilight/mystilight-8char) - Dependency-free JavaScript BaZi (八字) library with a full Shen Sha (神煞) system from Yuan Hai Zi Ping.
- [Shanyin Skills](https://github.com/East-ES/shanyin-skills) - Offline BaZi (八字) tools that show both charts when the birth time on a boundary date is unknown.

## 铁板神数 (Tieban Shenshu)

Tieban Shenshu (铁板神数, also written 鐵板神數 / 铁版神数) is a Chinese metaphysical system attributed to Shao Yong (邵雍) of the Northern Song. It derives a four-pillar chart as BaZi does, then uses kin data — parents' and spouse's zodiac animals, sibling counts — to converge the birth time down to the exact ke (刻) and fen (分), before mapping that single converged time onto a numbered verse corpus. The name means "nailed to the iron plate": one time in, one verse out.

- [Tieban Shenshu](https://github.com/tiebanshenshuapp-bot/tiebanshenshu) - Open research library (知识库) with four-language documentation, a browser-based four-pillar chart with true solar time, and eight teaching tools.
- [TiebanshenshuOS](https://github.com/Nanphy/TiebanshenshuOS) - Web-based system for prior-heaven ke-convergence (先天考刻) derivation.
- [TransformerShenShu](https://github.com/luluxinxin-love/TransformerShenShu) - Transformer-based reproduction of Tieban Shenshu number derivation from four pillars and kin data.

## 奇门遁甲 (Qi Men Dun Jia)

Qi Men Dun Jia (奇门遁甲) is an advanced Chinese metaphysical system used for divination, strategy, and date selection, based on a 9-palace grid (九宫) populated with stems, gates, stars, and deities.

- [kinqimen](https://github.com/kentang2017/kinqimen) - Python package for hour-, minute-, and day-based Qi Men Dun Jia (奇门遁甲) charts and a Streamlit demo.
- [Qimen-Dunjia](https://github.com/Maximilian-Winter/Qimen-Dunjia) - Python framework for Qi Men Dun Jia palace layout and interpretation.
- [qimen_dunjia](https://github.com/arc119226/qimen_dunjia) - JavaScript module for constructing Qi Men Dun Jia charts (奇門遁甲起盤模組).

## 大六壬 (Da Liu Ren)

Da Liu Ren (大六壬) is one of the Three Styles (三式) of Chinese divination, casting a chart from the Heavenly and Earthly plates (天地盘), Four Lessons (四课), and Three Transmissions (三传).

- [daliuren-web-engine](https://github.com/d1210182010/daliuren-web-engine) - Python Da Liu Ren (大六壬) web engine with day/night algorithms and AI-ready structured output.
- [daliuren_ok](https://github.com/zolagz/daliuren_ok) - Lightweight Python package for casting Da Liu Ren (大六壬) charts.
- [kinliuren](https://github.com/kentang2017/kinliuren) - Python package for Da Liu Ren (大六壬) with Four Lessons, Three Transmissions, and a Streamlit web app.

## 风水 (Feng Shui)

Feng Shui (风水) is the Chinese practice of arranging environments in harmony with natural energy flows (气, qi), encompassing compass-based (玄空飞星) and form-based (形势) schools.

- [Feng Shui Room Planner](https://chinesefortunetools.com/feng-shui/room-planner/) - Browser tool for arranging bedroom furniture, with feedback based on Feng Shui (风水) rules.
- [Fengshui](https://github.com/funfwo/Fengshui) - Python Xuan Kong Flying Stars (玄空飞星) chart generator with mountain and water star interpretation.
- [FengShuiCompass](https://github.com/0x7A7A6572/FengShuiCompass) - TypeScript Lo Pan (罗盘) compass tool for directional Feng Shui analysis with customizable rings.
- [mikaboshi](https://github.com/minagawah/mikaboshi) - Rust library of Feng Shui (风水) primitives: Ba Gua (八卦), Gan Zhi (干支), and the Nine Stars (九星).

## 农历/节气 (Chinese Calendar)

Tools for working with the Chinese lunisolar calendar (农历), the 24 solar terms (二十四节气), Heavenly Stems (天干), and Earthly Branches (地支).

- [chinese-calendar](https://github.com/liriansu-opus/chinese-calendar) - Python package for Chinese public holidays and workdays, with lunisolar date support.
- [jieqi](https://github.com/mayfower111/jieqi) - Python program computing the 24 solar terms (节气) to the second across multiple time zones.
- [lunar-java](https://github.com/6tail/lunar-java) - Java library for the Chinese lunar calendar, solar terms, stem-branch, and almanac data.
- [lunar-javascript](https://github.com/6tail/lunar-javascript) - JavaScript library for Chinese lunar/solar calendar conversion and solar term calculation.
- [lunar-mcp-server](https://github.com/AngusHsu/lunar-mcp-server) - MCP server exposing Chinese lunar calendar, solar term, and auspicious-date tools to AI assistants.
- [lunar-python](https://github.com/6tail/lunar-python) - Python library for the Chinese lunar calendar, solar terms, and stem-branch date conversion.
- [Lunar-Solar-Calendar-Converter](https://github.com/isee15/Lunar-Solar-Calendar-Converter) - Lunar/solar (农历/公历) date converter for 1900–2100 in C#, Java, Python, JavaScript, and Go.

## Learning Resources

- [Chinese Calendar Libraries vs. JPL DE421 — iching.tools](https://iching.tools/en/learn/bazi-calculator-accuracy) - Article testing ten solar-term (节气) libraries against NASA JPL DE421, with BaZi (八字) edge cases.
- [iztro Documentation — Zi Wei Dou Shu Guide](https://docs.iztro.com) - Official iztro docs covering Zi Wei Dou Shu palaces, stars, and luck-cycle calculation.
- [Joey Yap's BaZi Profiling Series](https://www.joeyyap.com/bazi) - Structured course materials for BaZi four-pillar analysis from a prominent Malaysian practitioner.
- [Qi Men Dun Jia Compendium — Joey Yap](https://www.joeyyap.com/qimen) - Reference text covering the theory and practical application of Qi Men Dun Jia.
- [The Ask Yi I Ching — manpo](https://askyi.app/i-ching-pdf/) - Free Chinese–English I Ching translation of all 64 hexagrams and 384 line texts, CC BY 4.0.
- [The Astrology of I Ching — W.A. Sherrill & W.K. Chu](https://www.amazon.com/Astrology-I-Ching-W-Sherrill/dp/0140192352) - Classic introduction to Liu Yao divination methodology.
- [The Complete I Ching — Alfred Huang](https://www.innertraditions.com/books/the-complete-i-ching) - Authoritative English translation of the I Ching with detailed hexagram commentary.
- [ziwei-doushu-wiki](https://github.com/ziweidoushu-info/ziwei-doushu-wiki) - Open-source Zi Wei Dou Shu wiki on the 14 main stars, 12 palaces, and Four Transformations (四化).

---

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request.
