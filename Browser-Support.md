Currently, reveal.js has five tiers of browser support: 

1. 3D Transforms version
2. 2D UI with only linear and page animations
3. 2D UI with no animation
4. 2D UI showing all slides in a vertical row
5. Absolutely no support - either nothing shown onscreen or screen contents mangled/disfigured
(Ignoring ESC key support as it would complicate things)

1st tier: __Chrome__, __Safari__, __Firefox__, and __IE10__.  
2nd tier: __Opera__, __Maxthon__, Android 2.3.7 stock browser, Dolphin 9.  
3rd tier: __IE9__, __Firefox 3.6__.  
4th tier: __IE8__, the __Kindle Fire Silk Browser 1.0__ and __Maxthon Mobile__.   
5th tier: __IE7 and lower__, __all non-JavaScript browsers__.  

(When no version # is specified, the current version, the previous version, and the next version are supported)

## Chrome GPU Blacklist
Some graphics cards are blacklisted in Chrome which leads to unexpected visual results. If affected you may see either bad performance as Chrome has fallen back on software rasterization or you may not get any 3D effects at all. You can try running chrome with the ```--ignore-gpu-blacklist``` flag to work around this.