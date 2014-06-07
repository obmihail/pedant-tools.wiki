# How to use pedant-screens tool

tool can work in any directory. For example i'm create ~/mytestproject directory

1. Create **urls.json** file (it's required)

    It's a list of urls, which need checking. For example format, look ~/pedant-tools/testproject/urls.json file.

2. Create **pedant.json** config file (it's optional) in your working directory

    Example configuration:
    ```json
    {
      "url_mask":""http://localhost:8080/mystaticfiles/#PRJ_NAME#/production/#ITEM_NAME#"",
      "prj_name":"my_awesome_project",
      "max_workers": 4,
      "fast":[ 
         {  "name":"PhantomJS", 
            "window_size":[800,600],
            "wd_url": "http://127.0.0.1:4445/wd/hub" , 
            "desired_capabilities": {"phantomjs.page.settings.resourceTimeout": "1000"} }
      ],
      "full":[
         { "name":"PhantomJS", 
           "window_size":[800,600],
           "wd_url": "http://127.0.0.1:4444/wd/hub" },
         { "name":"Firefox", 
           "window_size":[800,600], 
           "wd_url": "http://127.0.0.1:4444/wd/hub" },
         { "name":"Firefox", "window_size":[1024,768], 
           "wd_url": "http://127.0.0.1:4444/wd/hub" }
      ]
     
     }

    ```
    
    Parameters:
        - **prj_name** - name of your project. This name using for identification your project and taked screenshots. Optional parameter. By default your project name will be equal of folder name
        
        - **fast** - this is list of browsers for fast working mode
        
        - **full** - this is list of browsers for full working mode
        
        - **url_static_mask** - mask for static files. 
        Example: you have trololo.html file in working directory. 
        Working directory name is "Misha". 
        And this parameter value is "http://localhost/#PRJ_NAME#/#ITEM_NAME#". 
        Pedant find trololo.html in Misha directory and open next url: "http://localhost/MISHA/trololo.html"

3. run pedant-screens

    open console, open your working directory and run command "pedant-screens". You should see progress info:

    > Pedant started at 17-05-2014 15:06:56

    > 2 / 4 finished | Active workers: 2

    > Pedant finished at 17-05-2014 15:07:08

4. run phantomjs and selenium-server (if you have another browsers in config)

    > if you have alias - **phantomjs**

5. run pedant-server and open [http://localhost:8081/](http://localhost:8081/)

you should see web interface. You can:

- see report
- see last report
- approve image
- download approved images
- manage reports (delete)