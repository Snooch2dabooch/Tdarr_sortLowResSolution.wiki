A modified version of the pre-existing plugin "[checkVideoResolution/1.0.0](https://github.com/HaveAGitGat/Tdarr_Plugins/tree/master/FlowPlugins/CommunityFlowPlugins/video/checkVideoResolution/1.0.0)" For the video conversion platform "[Tdarr](https://github.com/HaveAGitGat/Tdarr)"

While they did all the hard work and know-how.. I just diddled around and modified it to suit my needs, as I collect lower resolution files to save HD space. Note: I am no expert at this, and you may wish to modify further encoding values, should you choose to also download my flow template along with this plugin.

<a href="https://imgbb.com/"><img src="https://i.ibb.co/9NkZCR4/check-Low-Res-Solution-Plugin.png" alt="check-Low-Res-Solution-Plugin" border="0"></a>


**## This plugin supports 240p,320p,360p,480p,720p,1080p,4KUHD,Other.**

I use the "Other" node to further branch down and split 1080p and up files into different branches:
Under 100MB - for medium encode and CRF25
Over 100MB - for fast encode and CRF32



**## My main goal is to check lower resolution videos, so you can:**
* _AVOID_ Converting 240p/320p/360p to 480p.
* Handle larger files over 1080p and attempt to scale down without 'too' much loss.
