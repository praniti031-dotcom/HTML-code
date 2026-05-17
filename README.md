<!DOCTYPE html>
<html>
    <head>
        <title>
            Buttons practice
        <link rel="stylesheet" href="buttons.css">
        </title>
        <style>
    .subscribe-button {
        background-color:rgb(200, 0, 0) ;
        color: white;
        border: none;
        height: 36px;
        width: 105px;
        border-radius: 2px;
        cursor: pointer;
        margin-right: 8px;
        transition: opacity 0.15s;

    }
    .subscribe-button:hover {
        opacity: 0.6;
    }
    .subscribe-button:active {
        opacity: 0.5;
    }

    .join-button {
        background-color: white;
        color: rgb(41, 118, 211);
        border-color:rgb(41, 118, 211);
        border-style:solid;
        height: 36px;
        width: 62px;
        border-radius: 2px;
        margin-right: 8px;
        cursor: pointer;
        transition: background-color 1s,color 1s;
        padding-left: 10px;
        padding-top: 5px;
    }
    .join-button:hover {
        background-color: rgb(41, 118, 211);
        color: white;
    }
    .join-button:active{
        opacity: 0.7;
    }
    .tweet-button {
        background-color:rgb(2, 158, 255);
        color: white;
        border: none;
        height: 36px;
        width: 70px;
        border-radius: 18px;
        font-weight: bold;
        font-size: 15px;
        cursor: pointer;
        transition: box-shadow 0.15s;
    }
    .tweet-button:hover {
        box-shadow: 10px 10px 10px rgba(0,0,0,0.5);
    }
        </style>
    </head>
    <body>
        <button class="subscribe-button">SUBSCRIBE</button>
        <button class="join-button">JOIN</button>
        <button class="tweet-button">Tweet</button>
    </body>
</html>
