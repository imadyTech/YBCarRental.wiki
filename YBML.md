# Introduction

OK, YB stands for the college I am studying, the Yoobee College of Creative Innovation, Auckland. 
ML means some kind of markdown language, similar to HTML, XAML, or YAML. However as a creative toy created in short period, YBML has limited function due to the experimental nature.

***



# YBML syntax

*   A **comment line** ends with a '#' but it's ok to have # at begin or middle of the line. 
                    
*   Empty line are not processed.

*  For a long, long line, use '&' at end of a line to concat with next line.

*  !!! Avoid using ':' or ';' as they are special separators; Otherwise I don't know what happens!

*  !!! Use identical integer Id for views and viewItems.

*  !!! Hard protocol, ListHead item start with "&lt;col&gt;".

*  !!! Hard protocol, viewItem start with "&lt;item&gt;".



                   This application builds views with YBML format                                          
                     Copyright Zhenqun Shen 2023, Yoobee College                                           

# Examples

##The first view with greeting only.##

Id:100;Title:WelcomeView;ViewType:WelcomeView;GotoView:MainMenuView;w:120;h:29;Source:;&

<item>1:Id:1!x:20!y:11!isCentral:0!w:80!h:1!ItemType:TextItem!Content:   #####      ###      #######   !;&

<item>2:Id:2!x:20!y:12!isCentral:0!w:80!h:1!ItemType:TextItem!Content: ##         ##   ##    ##     ##                    /----------------\!;&

<item>3:Id:3!x:20!y:13!isCentral:0!w:80!h:1!ItemType:TextItem!Content:##        ##       ##  ##     ##              /====/           =======\!;&

<item>4:Id:4!x:20!y:14!isCentral:0!w:80!h:1!ItemType:TextItem!Content:##        ##       ##  ########     ____'''''/     -----__|__________==\!;&

<item>5:Id:5!x:20!y:15!isCentral:0!w:80!h:1!ItemType:TextItem!Content:##        ###########  ##   ##     QQ______________+++++===|===######$$$$$\QQ!;&

<item>6:Id:6!x:20!y:16!isCentral:0!w:80!h:1!ItemType:TextItem!Content: ##       ##       ##  ##    ##    |=======================================|!;&

<item>7:Id:7!x:20!y:17!isCentral:0!w:80!h:1!ItemType:TextItem!Content:   #####  ##       ##  ##     ##          \__/                     \__/!;&

<item>8:Id:8!x:0!y:20!w:120!h:1!ItemType:TextItem!Content:Copyright @Zhenqun Shen!Background: !isCentral:1!isFocused:0!isSelected:0!isHidden:0!;&

<item>9:Id:9!x:0!y:21!w:120!h:1!ItemType:TextItem!Content:Splash Design - Ann and Grace!Background: !isCentral:1!isFocused:0!isSelected:0!isHidden:0!;&

<item>10:Id:10!x:0!y:24!w:120!h:1!ItemType:TextItem!Content:Yoobee College of Creative Innovation!Background:.!isCentral:1!isFocused:0!isSelected:0!isHidden:0!;

Above definition could be rendered into a view like this:
![image](https://github.com/imadyTech/YBCarRental/assets/7894361/7a624cd4-8ca6-409f-8eb0-ba4194f63942)
