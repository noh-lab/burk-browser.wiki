# Coloring Logic

1. in VSCode: navigate to src/JBrowse/View/FeatureGlyph/Box.js and identify the function you want to modify. This will likely be something like the already modified function shown below.
```
// background
        var bgcolor = style( feature, 'color' );
        var f_name = feature.get('name').slice(0,2);
        var f_ss = feature.get('type').slice(0,3) == "sec";
        if( f_name == "T1" && f_ss){
            context.fillStyle = "rosybrown";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( f_name == "T2" && f_ss){
            context.fillStyle = "goldenrod";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( f_name == "T3" && f_ss){
            context.fillStyle = "olive";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( f_name == "T4" && f_ss){
            context.fillStyle = "chocolate";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( f_name == "T5" && f_ss){
            context.fillStyle = "brown";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( f_name == "T6" && f_ss){
            context.fillStyle = "maroon";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( f_name == "Ta" && f_ss){
            context.fillStyle = "burlywood";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( f_name == "Fl" && f_ss){
            context.fillStyle = "olive";
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else if( bgcolor ) {
            context.fillStyle = bgcolor;
            context.fillRect( left, top, Math.max(1,width), height );
        }
        else {
            context.clearRect( left, top, Math.max(1,width), height );
        }
```
2. Modify this function as needed, adding names of features and the desired coloring changes.
3. Save, commit, and merge changes. 
4. Follow the steps to [deploy](https://github.com/noh-lab/burk-browser/wiki/Deploying) your change.
5. Refresh the browser, making sure to also clear the browser cache.