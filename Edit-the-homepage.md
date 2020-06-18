Maybe the first thing you want to do is edit the home page.  

Foxy works in two ways, you can edit the homepage with your custom html editing the view located in views/home/tmpl/home.php or you can edit the config.json file in the root of this view (views/home/config.json).  

The second method needs more explanations, if you take a look at the config file you will see how it works, the page renders a jumbotron and a marketing blocks, this blocks are located in assets/blocks/ and this files has the same arguments that the config file.  

Create blocks that you need and use the key {argN) where N is a correlative number, the foxy core replace this arguments with the configuration settings and render the block in the view.  

This arguments can be translatables, if you need a more than one language in your site use strings starting with the word TRANSLATABLE_ for example if you try TRANSLATABLE_FOXY_MENU_HOME in the config.json file the application will search this string in the language files and will print the result.

If you choose the first way using your own html and php to access data with functions Foxy has a lot of predefined methods that we will explain in further chapters.

