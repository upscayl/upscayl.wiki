If you run into problems with Upscayl, here are a few ways to fix it.

### HELP US EXTEND THIS LIST BY SUBMITTING SUGGESTIONS IN [ISSUES TAB](https://github.com/upscayl/upscayl/issues)🙏🏻

# General Fixes
- If you're a Windows user, [set the app on performance mode](https://youtube.com/watch?v=sxvs6qYHJmc) and make sure you have the right redistributables.
- On Windows, try [DirectX repair](http://blog.csdn.net/vbcom/article/details/6962388).
  - @JZeravik has reported that [disabling switchable graphics](https://nvidia.custhelp.com/app/answers/detail/a_id/5182/~/unable-to-launch-vulkan-apps%2Fgame-on-notebooks-with-amd-radeon-igpus) also solves this.
- Reinstall graphics drivers (note that this may not be needed if your drivers are already the latest)
- Reinstall the app

# Weird Output
When you set the scale to x2 or x3 and try to upscale the images, your results might end up looking like this: 
<img src="https://github.com/upscayl/upscayl/assets/25067102/36e77967-8657-4439-8195-572c7a11ce74" width=500px>



This option is **experimental** because not all models support x2 and x3. 
All the default models only support x4.   
**Solution**: Set the scale to x4.