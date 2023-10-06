# Introduction

YBConsoleViews is an abstract layer of text-based visual framework supports control components (similar to WPF or other GUI frameworks). Unlike the standard C++ iostream, everything inside the console are acturally view objects. The YB_ViewBasis is the base class of view, which might contains multiple YB_ViewItem.

Unlike the WPF, the YBConsoleViews is a simplified framework so that user logic code are only working at the level of YB_View. That means you are unlikely to attach logic to the YB_ViewItem or union multiple items to a new control item.

The visual definition could be persisted to local file by referring the project.

***



