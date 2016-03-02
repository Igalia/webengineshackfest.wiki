# Web Engines Hackfest 2015

**URL**: http://www.webengineshackfest.org

**Twitter**: [@webhackfest](https://twitter.com/webhackfest)

## Scheduling

              | Mon 7th | Tue 8th | Wed 9th
:------------:| :--------:|:--------:|:---------:
10:00 - 10:30 | **"Kick-off Presentation"** by _Martin Robinson_ | [**"Going upstream: the future (or lack thereof) of WebKit Clutter"** by _Gustavo Noronha_](https://youtu.be/zn-FWJF8A5Y?list=PL4sEzdAGvRgAMfxwUK2sAQcq5EdmDV3eW) [[Slides](http://www.webengineshackfest.org/slides/going-upstream-the-future-or-lack-thereof-of-webkit-clutter-by-gustavo-noronha.pdf)] | [**"Streams API and you"** by _Xabier Rodríguez Calvar_ & _Youenn Fablet_](https://youtu.be/O94an4pZfb4?list=PL4sEzdAGvRgAMfxwUK2sAQcq5EdmDV3eW) [[Slides](http://www.webengineshackfest.org/slides/streams-api-and-you-by-xabier-rodriguez-calvar-and-youenn-fablet.pdf)]
10:30 - 13:30 | **Hacking** | **Hacking** | **Hacking**
13:30 - 15:00 | _Lunch [The Babel](http://thebabel.es/)_ | _Lunch Buffet_ | _Lunch Buffet_
15:00 - 15:30 | [**"HTTPS Achievements and Challenges"** by _Michael Catanzaro_](https://youtu.be/CtxPEoZ-6lU?list=PL4sEzdAGvRgAMfxwUK2sAQcq5EdmDV3eW) [[Slides](http://www.webengineshackfest.org/slides/https-achievements-and-challenges-by-michael-catanzaro.pdf)] | [**"Recent Blink improvements in Text & Layout"** by _Dominik Röttsches_](https://youtu.be/Plhnr7mPhxw?list=PL4sEzdAGvRgAMfxwUK2sAQcq5EdmDV3eW) [[Slides](http://www.webengineshackfest.org/slides/recent-blink-improvements-in-text-and-layout-by-dominik-rottsches.pdf)] | [**"MathML in Web Engines"** by _Frédéric Wang_](https://youtu.be/1KfmYqKN9Tg?list=PL4sEzdAGvRgAMfxwUK2sAQcq5EdmDV3eW) [[Slides](http://www.webengineshackfest.org/slides/mathml-in-web-engines-by-frederic-wang/mathml/)]
15:30 - 21:00 | **Hacking** | **Hacking** | **Hacking**
21:00 - 22:30 | _Pizza_ | _Dinner [Adega O Bebedeiro](http://www.adegaobebedeiro.com/)_ | _Open Dinner (tapas, [Cambalache](http://www.pizzeriascambalache.es/), kebab, octopus, etc.; you decide)_
22:30 - ... | **Crazy hacking** | **Crazy hacking** | **Crazy hacking** | **Crazy hacking**

### Lightning talks
* Date: Tue 8th - 17:00
* Duration: ~5min each
* Talks (**"Title"** by _person_):
  * **"Webview tag for webapps implementation"** by _Andrey_
  * [**"The browser as a tool for print publications"** by _Eric Schrijver_](http://write.osp.kitchen/s/web-engines-2015.md)

### Breakout sessions

#### MathML
* Date: Monday 7th - 10:30 - 11:30
* People: alex, lajava, martin, joanie, fredw, rego, drott
* Tasks:
  1. Remove flexbox dependency (C++ and CSS, in theory this should not break a11y) and fix test failures (check rendering and accessibility).
  2. Submit proposal to Apple
  3. Reduce complexity of RenderTree (get rid of anonymous trees, in theory this should not break a11y)
    - MathMLRenderBlock
    - MathMLRenderFraction
    - MathMLRenderRoot
    - MathMLRenderRow
    - MathMLRenderScripts
    - MathMLRenderUnderOver
  4. Add more tests (conformance and performance)
  5. Future Blink implementation.
    - Either import WebKit's support when improved (code cleaned up, high math rendering quality)
    - Or an Houdini implementation using an extended font API (OpenType MATH table, access to non-Unicode glyphs, font metrics... cf "MathML in HTML5" implementation note) 
  6. Misc: What about math accessibility, selection, editing?

#### WebKitGTK+
* Date: Monday 7th - 17:30 - 18:30
* People: KaL, kov, clopez, mcatanzaro, tpopela, zan, martin, msanchez, changseok, yoon, em
* Tasks: 
  * …

#### WebKitEFL
* Date: Monday 7th - 18:30 - 19:30
* People: gyuyoung, KaL, zan
* Tasks:
  * …

#### Multimedia, MediaSource and Streams API
* Date: Monday 7th - 19:30 - 20:30
* People: calvaris, youenn, philn, eocanha, KaL, zan, yoon
* Tasks:
  * Improve current MSE implementation.

#### Layout in Blink and WebKit
* Date: Tuesday 8th - 10:30 - 11:30
* People: drott, lajava, rego, svillar, changseok, zan, joao
* Tasks:
  * ...

#### WebKit for Wayland
* Date: Tuesday 8th - 11:30 - 12:30
* People: zan, clopez, yoon, csaavedra, changseok, KaL, mcatanzaro, em
* Tasks:
  * ...

#### All WebKit Ports
* Date: Tuesday 8th - 12:30 - 13:30
* People: gyuyoung, KaL, zan, mcatanzaro, yoon, em, kov
* Tasks:
  * ...

#### Epiphany
* Date: Tuesday 8th 15:30 - 16:30
* People: KaL, kov, clopez, mcatanzaro, csaavedra, arnaud, tpopela, zan, em
* Tasks:
  * ...

#### Graphics and Fonts
* Date: Tuesday 8th - 16:30 - 17:30
* People: yoon, zan, changseok, mcatanzaro
* Tasks:
  * ...

#### Servo
* Date: Tuesday 8th - 17:30 - 18:30
* People: martin, joao, fredw, zan, kov
* Tasks:
  * ...

#### WebKitGTK++
 * Date:Tuesday 8 - 18:30 - 19:30
 * People: folks
 * Tasks:
   * ...

## Reports

* [**MathML at the Web Engines Hackfest 2015**](http://www.maths-informatique-jeux.com/blog/frederic/?post/2015/12/20/MathML-at-the-Web-Engines-Hackfest-2015) by _Frédéric Wang_ (20 Dec 2015)
* [**Layout Topics on the Web Engines Hackfest 2015**](http://blogs.igalia.com/mrego/2015/12/21/layout-topics-on-the-web-engines-hackfest-2015/) by _Manuel Rego_ (21 Dec 2015)
* [**Web Engines Hackfest according to me**](http://blogs.igalia.com/xrcalvar/2016/02/01/web-engines-hackfest-according-to-me/) by _Xabier Rodríguez Calvar_ (01 Feb 2016)
* [Improving Media Source Extensions on WebKit ports based on GStreamer](http://eocanha.org/blog/2016/02/18/improving-media-source-extensions-on-gstreamer-based-webkit-ports/) by _Enrique Ocaña González_ (18 Feb 2016)
* ...

## Attendees

Name | Arrival | Departure Date | Dietary restrictions (Fish/Meat/Vegetarian/Vegan/etc.)
-----|----------------------------|-------------------|--------------------------------|---------------------|---------------
Alberto García | 7 Dec | 10 Dec | |
Alejandro G. Castro | LCG 5Dec 14:00 | LCG 13Dec 11:35 | Vegan/No oil |
Andrey Fedorov | | | |
Arnaud Bonatti | | | |
Carlos A. López Pérez | | | |
Carlos García Campos | LCG @ <br/> 6 Dec 23:05 | ??? | |
ChangSeok Oh | LCG @<br/>6 Dec 15:35 | LCG @<br/>12 Dec 12:15 | |
Claudio Saavedra | | | Vegetarian |
Dominik Röttsches | LCG 6Dec 23:05 (IB516)| LCG 10Dec 06:40 (IB511) | |
Emanuele Aina | LCG 6Dec 23:05 (IB0516) | LCG 10Dec 13:30 (IB0513) |
Enrique Ocaña González | 6 Dec evening | 13 Dec | |
Eric Schrijver | LCG @ <br/> 7 Dec 12:50 | LCG @ <br/> 9 Dec 17:35 | |
Frédéric Wang | LCG 4Dec 16:55 (IB524) | LCG 11Dec 15:30 (IB529) | |
Gustavo Noronha | | | |
Gwang Yoon Hwang | LCG 6 Dec 15:35 | LCG 14 Dec 12:15 | |
Gyuyoung Kim | LCG 5Dec 23:05 | LCG 10Dec 09:20 | |
Hyo Kim | LCG 7Dec 12:50 | LCG 10Dec 09:20 | |
Javier Fernández | local | | |
Joanmarie Diggs | | | Vegetarian (allergic to mushrooms) |
João Oliveira | 7 Dec |10 Dec |Vegetarian |
Junegeol Kim | | | |
Manuel Rego | 7 Dec | 10 Dec | |
Mario Sánchez Prada | LCG 6Dec 20:30 | LCG 10Dec 15:40 | |
Martin Robinson | Train station @ <br/> 7 Dec 7:48 | LCG @ <br/> 14 Dec 7:00 | Vegetarian |
Michael Catanzaro | LCG @ <br/> 5 Dec 12:50 | LCG @ <br/> 14 Dec 09:20 |
Philippe Normand | LCG 6/12 21:20 | LCG 14/12 07:00 | |
Ryuan Choi | LCG 5Dec 23:05 | LCG 10Dec 09:20 | |
Sergio Villar Senín | | | |
Tomas Popela | LCG @ <br/> 6 Dec 21:20 | LCG @ <br/> 10 Dec 07:00 | |
Xabier Rodríguez Calvar | local | | |
Youenn Fablet | LCG @ <br/> 6 Dec 23:05 | LCG @ <br/> 9 Dec 18:00 | |
Žan Doberšek | LCG @ <br/> 6 Dec 23:05 | LCG @ <br/> 14 Dec 9:20 | |


## IRC channel

[`#webengineshackfest`](http://webchat.freenode.net/?channels=#webengineshackfest) on freenode.net

## Sponsors

[![Web Engines Hackfest 2015 Sponsors](http://www.webengineshackfest.org/img/logos/sponsors.png "Web Engines Hackfest 2015 Sponsors")](http://www.webengineshackfest.org/#sponsors)