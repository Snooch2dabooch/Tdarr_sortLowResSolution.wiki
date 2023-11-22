This "[Tdarr](https://github.com/HaveAGitGat/Tdarr)" Flow Template (along with [lowResSolution.js](https://github.com/Snooch2dabooch/Tdarr_sortLowResSolution/blob/main/checkLowResSolution.js) plugin) is aimed at re-encoding your lower res (mostly under 720p, with some 1080p and rarely higher) into lower size files, while trying to keep decent quality.
The modified video sorting plugin aims at sorting lower resolution files, up to 1080p.
My specific flow template handles **240p,320p,360p,480p,720p,1080p,4k,Other**.


I **match up 240p,320p,360p,480p,720p,1080p**. **4K re-encode as 1080p**


**--OTHER--**
* _Run a check to see if its a random odd resolution, or high bitrate._ 
   * If high bitrate, I run it to a file checker:
     * If under 100MB it goes to the Medium speed CRF-25 branch. 
     * Over 100MB goes to the "top end" 1080p Fast speed CRF-32. 

I hope this template suits your needs if you are also not too concerned with large high quality files, and just want to minimize your database. Monitor the outputs and modify the encoding values as you see fit. Enjoy!

<a href="https://ibb.co/xMvc2qq"><img src="https://i.ibb.co/2j2LF33/FlowMap.png" alt="FlowMap" border="0"></a>