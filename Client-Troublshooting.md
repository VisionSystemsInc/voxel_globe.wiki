# FAQ #

* The cesium globe isn't loading, and even https://get.webgl.org/ isn't loading webgl suceessfully

    * Other Symptoms - Start firefox from command line. If you see messages like

        ```
        GLContext is disabled due to a previous crash.|[10][GFX1-]: 
        GLContext is disabled due to a previous crash.[GFX1-]: 
        GLContext is disabled due to a previous crash.
        ```

    * Solution: Enter `about:config` in your url bar, and change `gfx.crash-guard.status.glcontext` from 3 to 2, reload page and it should be working