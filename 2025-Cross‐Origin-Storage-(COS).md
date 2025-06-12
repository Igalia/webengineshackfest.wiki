# Cross-Origin Storage (COS)

## Breakout session at the Web Engines Hackfest 2025

**Created:** 2025-06-03  
**Last updated:** 2025-06-03

**Presenters:**

* [Thomas Steiner](mailto:tomac@google.com)  
* [Christian Liebel](mailto:christian@liebel.org)

**Present** (optional)**:**

* You  
* You  
* And you  
* …

# Notes

Issue: [https://github.com/Igalia/webengineshackfest/issues/68](https://github.com/Igalia/webengineshackfest/issues/68)   
Slides: [Cross-Origin Storage (COS)](https://docs.google.com/presentation/d/1Tt2FCMYZF_-wduU-_2xvUhASY95Dlh66iICbc7IlnLs/edit?usp=sharing)

Problem: several web apps might want to use the same model. So, each one of them will need to download those big models (e.g., in order of GBs, or several GBs).  
This has several problems (wasteful, not much free storage on some devices, etc…).

Two observations about resources:

* Often hosted in several CDNs, but with different URLs. Using hashes might be a better idea  
* (missed the second one: was it about having fallbacks for the same resource?)

Already some requests for support (https://github.com/explainers-by-googlers/cross-origin-storage/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22expression%20of%20support%22):

* Transformers.js  
* WebLLM

# Questions

1. Why not just use HTTP headers instead of JS API? Something similar to CORS which would disable cache partitioning when allowed.  
   * To use hashes rather than URLs  
     1. Aren't ETag headers possible as hashes?  
        1. How to do this with URLs?  
           1. How about this: user agent issues HEAD request for a URL, gets back ETag response header, compares the hash with its cache and if user allows it, the file is taken from cache instead of downloading.  
   * Custom scheme (cos://\<hash\>)?  
2. Permissions: Don’t reveal that the user has rejected the request.  
   * A: User agents could lie, requires deeper thinking.  
3. Why an array?  
   * Applications typically need more than one file, e.g. WebLLM where the weights are in chunks, several hundred depending on the model  
4. Can you store file names to the SHA256 hashes, e.g. for a cache contents UI  
   * Difficult for i18n  
5. \[Anne\] Previous attempts failed due to fingerprinting concerns etc.  
   * \[Tom\] Different perspective now with huge AI models  
   * \[Chris\] Not having a cross-origin caching mechanism will effectively prevent broader usage of WebLLM etc. because user’s disks will fill up quickly  
   * \[Anne\] Model versions will also change, so you may have to cache multiple versions of the model → isn’t there king making in the hash?  
6. \[Shane\] Global approval of certain data files?  
7. \[Shane\] Locale data loading use case  
   * … language packs for digitally disadvantaged languages  
8. Why would allowlist be ok? What is the reasoning behind that?  Wouldn’t each country want that models from their companies/universities/etc. would be in the allow list (at least when it comes to the speech recognition).   
   * \[Chris\] Wouldn’t need the allowlist personally  
9. Rely on file sizes? Minimum size?  
   * \[Tom\] It’s easy to inflate files to make them bigger  
10. Cross-Origin Storage API seems to be an augmentation of the cache API  
    * \[Chris\] It’s based on HTTP requests, so we’re back to the monarch making  
11. \[Shane\] For the allowlist of non-prompt resources, you could start with an empty list and let the user decide if in the future there should be prompting when the same resource is requested by a different origin. 
