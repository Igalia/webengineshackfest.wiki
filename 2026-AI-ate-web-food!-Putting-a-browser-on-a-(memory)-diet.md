# WEH 2026 - AI ate web food! Putting a browser on a (memory) diet

* GitHub issue: https://github.com/Igalia/webengineshackfest/issues/82
* URL: https://meet.jit.si/WEH2026-browser-diet
* Slides: https://dape.pages.igalia.com/weh-2026-ai-and-memory-breakout/

* Lorenzo: coordinating the Igalia Chromium team. Optimizing resources usage is a general area of interst for companies that reach out to us with needs on Chromium-based projects 
* Miguel: explains that is a C++ developer working on web engines for some time, and is looking to understand better what can be done to improve.
* Alex: Chromium developer at Igalia. He has curiosity on mechanisms to use for improving in browsers resources consumption
* Simon: works in Servo and is interested to learn things he could apply from Chromium strategies into his project.
* Antonio: Igalia chromium team. Memory has been a constant issue for us, comparing how different webengines were doing, and constant factor considered when working on different upstream areas.
* Shin: Chromium team at Igalia. Not currently focusing on specific memory problems on current tasks, but looking forwards to learn more what could be done differently.
* Sergio: Igalia. Memory is a concern in general when working in different kind of projects, so interested in the contents of the session.
* Yeunjoo: Member of Igalia chromium team. Memory management was an issue she had to work in the past, now people can also get input from agents to optimize and understand status of these days.
* Piyush: Igalia, memory was relatively cheap in the past, but now that is less affordable wants to hear more.
* Sahit: memory is very important for their work, specially on iOS.They have to keep memory as smally used as possible
* Markus: NVIDIA, working in performance, so totally feels what Jose was explaining, and people was not thinking enough in that in the past. While undestands the challenges, is happy to know that resources need to be used more efficiently. Requiring data to load into memory in the right time, etc. What can be done on the browser side.
* Vincent: mozilla, is curious to know about the different approaches being presented as areas to get optimizations.
* Mozilla: debugging memory leaks for 10 years in firefox but also in websites, also use of cross origin iframes for ads cause spawning processes 
* mathew mozilla spidermonkey. Understanding how to manage spidermonkey might crash on low memory constraints
* Jan mozilla: part of his job is decide if use more memory and be faster, or less memory and be slower. So far was going faster.
* Marina: apple. Curious on the topic, working as webdeveloper, so is also curious aboiut AI features on the web and how can impact.
* Maria: apple, looking more on the compatibility side, and how any changes could have impact on users
* Seoko: Web Platform team igalia. I would like to see how can we make an extra room in memory because the memory prices goes higher and higher.
* Oriol: Igalia, servo. As simon said there's room for improvement
* Stephen: Igalia webplatform team. Many years in Chromium too, and performance interesting for him in general.
* Max Igalia chromium team. Has been in projects where memory was not an issue, but willing to know more on how to be more efficient using it.
* Bloomberg: they are managing the rendering part, and memory is the main problem. Their application is special as has a long time to live, so less time to cleanup, and many different applications, tabs, so they have to show many things in screen a the same time and can't stop things in the background. Also heavy DOM usage, big tables. Hit CSS variables taking too much mem, s overy interested in this topic.
* Bloomberg: When they run chromium, also there are other components running on those processes, s othere are also restrictions on how layout looks like.
* Paulo: engineer working on v8 and optimization is very important
* Jon Bloomberg as well
* Luna making own engine
* Sohan, arkweb openharmony for huawei. Memory is important as Chromium has lowend profiles, but enalbing them migh impact user interactoin. WebKit might have some strategies that are also potentially helpful
* Huawei also in the context of servo, they are also willing to understand more about the usecases that might be benefitial for them
* Emilo: mozilla. They are all the time talking about speed/memory tradeoff
* Abhijeet igalia chromium team and curious
* Martin: servo, willing to know more about the possible topics which could be applied
* Rego: coordinating webplatform team
* Shubham: huawei servo engine. Quite interesting topic, so trying to understand more
* Manuel: while not working directly in webengines at the moment, wants to know any kind of potential optimizations he could use.

José Dapena continues with the explaination of the slides, and explains the kind of constraints that he is having on the projects he's working on. Memory would be half of the cost of the devices where some products are being shipped. In consumer devices in general, they might have less memory in the future tham they have today. So is important when to use strategies on when actively triggering memory thresholds to free memory in the right moment.

Is asked if some techniques used at Linux Kernel or VM level, if KSM is enabled to use those strategies. According to Dape, Chromium has improved and has visibility of the memory at a kernel level, and there's potential ongoing work to get more info from there, GPU driver side, etc. 

Factors are not only memory (and cost), but also power and its implications on environmental impact. Opening discussion to know when people is doing those tradeoffs between performance/memory.

The question is complex, because sometimes different components are figthing for memory. The tradeoff is not always an option when things have to be recalculated.

There's also responsibility on people developing webcontents, to have a more responsible usage of resources. The question is, could memory tracking ve implemented in the browser? Is explained that the information is already available, but perhaps could be made more explicit, to incentive developers that they are wasting resources.

Sometimes can be a browser bug. Debugging memory on websites is challening, can be done using the tooling, and website doesn't know why resources are being not used efficiently, so better tooling for developers is a good idea. Browsers could maybe implement different types of schemas for certain scenarios. Debugging leaks is 

Chromium has memory infra about all the memory that is being used, and use some rankings if they are not scoring well, but also OS have memory pressure listeners. Could browsers have these demons run more often? Is response time droping? how to make userexperience be smoother.

Is also complex to get from memory snapshots to actionable changes on the webdevelopers. So is also hard to share back this info. Browser vendors have ways to put pressure on website developers, while ranks are disappearing. There's low hanging fruit and getting more agressive starting to not show things, as a way to circle back the problem happening. There could be mechanisms improved this way.

There can be also work to reduce redundant usage of data. Also, there's a reporting API, so browsers cand send things back to the consumer as a good way to give feedback. There are other ecosystem of improvements that can be coming in the future. We should encourage things like (https://e18e.dev/)

DOM size is also a relevant factor, binary size of the code when JIT intervens, there are different things where the engine can do better. Other parts usually are making life easier for developers, having core web vitals for performance and see in devtools that memory score is failing for this and that to make ecosystem safer.

Wrt to speed vs mem tradeoff, there are others. When implementing Grid layout there was memory vs code simplicity. Sometimes was needed to change data structures into a more complex code and harder to maintain, but better in terms of efficiency. Is important to have these in mind too.

Also more features are being added while all is getting more technically more complex. Are there any performance metrics on how much resources could be using, or others might be deprecated if could be providing some valid value. There are new pseudo selectors wich might be adding some consumptions. Chromium binary size is an issue to. Doing a lot of things, but gets larger, Android apk bundle is also a good example. According to Jose, might be a good idea to be more ambicious on telemetry information to decide.

Dape continues by explaining trusting the information gathered from inputs harder to attribute. Is quite complex wich part of the DOM traversing, the CSS, whatever, would be useful to track which is the specific issue. About shared methodologies, even there are no existing documentation on expected limits, would be good to have some agreed indicators. Some kind of expectations for the browser to know how large the DOM is going to be or the amount of memory to be used, then can help heuristics to act more aggresively. Having like 'this is my memory budged, over that you can kill me', those things could ineeded help.

There's the situation of leaked ghost windows memory, there might be ways to have references between iframes to help freeing them.

Also developers should have some guidelines for using the right web features guidelines, that some are more expensive that might not be used depending on the target platform.

On the topic of what the webplaform owes and main problems and questions, putting things on backgrounds might mean different things, and images might be in cache, so depending on the cost of processing it, memory pressures should manage them differently. Could those images could be loaded differently based on that.

These areas as platform owners, aside from helping developers to improve, is what 'browsers' can do to automatically save more memory directly. Put uncompressed images on disk (depending on desktop/embedded scenarios) and formats more or less expensive to process. Chromium implented that on 2020 about packed images.

It's also possible to make improvements without conceding on any of the possible tradeoffs. Most of low hanging fruit are already done, but rearchitecturing some things could be improved (image caches, scrolling, etc...). Other interesting example is 10/5 ago, Chromium used RAM if was available uneless a memory pressure mesagge was triggered, and background tasks where being used. Now things are fred even if not on a pressure situation, being more aggressive by default (just don't use it because you have it available).

Sometimes reducing memory usage also improves speed too, involving simpler mechanisms to load data or better structures.

ROI from a browser perspective, is having more users actually relying on that engine. Could be possible to have some memery benchmark metrics too? It seems that having memory benchmarks are more complex to define. Longer usage time is also a selling factor. Chromium has some telemetry data which can be used to have precision data, and a good point from browser bench perspective on top of the usal speed ones.




