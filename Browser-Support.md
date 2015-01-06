Currently, reveal.js has four tiers of browser support: 

1. Full support
2. No transitions
3. All slides in one tall scrollable page
4. Not supported

1st tier: __Chrome__, __Safari__, __Firefox__, __Opera__ and __IE10-11__.  
2rd tier: __IE9__, __Firefox 3.6__.  
3th tier: __IE8__, the __Kindle Fire Silk Browser 1.0__ and __Maxthon Mobile__.   
4th tier: __IE7 and lower__, __all non-JavaScript browsers__.  

(When no version # is specified, the current version, the previous version, and the next version are supported)

## Chrome GPU Blacklist
Some graphics cards are blacklisted in Chrome which leads to unexpected visual results. If affected you may see either bad performance as Chrome has fallen back on software rasterization or you may not get any 3D effects at all. You can try running chrome with the ```--ignore-gpu-blacklist``` flag to work around this.