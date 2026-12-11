# Ex.06 Book Front Cover Page Design
## Date:01-12-2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Dreaming in Pixels</title>

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Montserrat:wght@300;400;500&display=swap" rel="stylesheet">

    <style>

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: #171329;
            padding: 20px;
        }

        /* BOOK COVER */
        .book {
            width: 390px;
            height: 590px;
            position: relative;
            overflow: hidden;
            border-radius: 5px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.6);
        }

      
        .book img {
            position: absolute;
            width: 100%;
            height: 100%;
            object-fit: cover;
            top: 0;
            left: 0;
        }

        /* DARK OVERLAY */
        .overlay {
            position: absolute;
            inset: 0;
            background: linear-gradient(
                to bottom,
                rgba(35, 20, 65, 0.30),
                rgba(40, 25, 65, 0.15),
                rgba(20, 15, 45, 0.65)
            );
        }

        /* BORDER */
        .border {
            position: absolute;
            inset: 17px;
            border: 1px solid rgba(255,255,255,0.65);
            z-index: 2;
        }

        /* TOP TEXT */
        .top-text {
            position: absolute;
            top: 65px;
            width: 100%;
            text-align: center;
            font-family: 'Montserrat', sans-serif;
            font-size: 12px;
            letter-spacing: 5px;
            color: #fff0f8;
            z-index: 3;
        }

        /* TITLE SECTION */
        .content {
            position: absolute;
            top: 25%;
            width: 100%;
            text-align: center;
            padding: 15px;
            z-index: 3;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: 52px;
            font-weight: 600;
            font-style: italic;
            line-height: 1.12;
            letter-spacing: 1px;
            color: #fffaff;
            text-shadow: 2px 3px 15px rgba(30,10,50,0.8);
        }

        /* SUBTITLE */
        .subtitle {
            margin-top: 25px;
            font-family: 'Cinzel', serif;
            font-size: 11px;
            line-height: 2;
            letter-spacing: 2px;
            color: #ffe8f4;
            text-shadow: 1px 2px 8px #302044;
        }

        /* SMALL DIVIDER */
        .divider {
            margin: 25px auto;
            color: #fff0ce;
            font-size: 21px;
            letter-spacing: 5px;
            text-shadow: 0 0 12px #fff;
        }

        /* DESCRIPTION */
        .description {
            font-family: 'Montserrat', sans-serif;
            font-size: 10px;
            letter-spacing: 2px;
            line-height: 2;
            color: #fff8ff;
        }

        /* BOTTOM STARS */
        .stars {
            position: absolute;
            bottom: 100px;
            width: 100%;
            text-align: center;
            z-index: 3;
            font-size: 25px;
            letter-spacing: 8px;
            color: #fff1d1;
            text-shadow: 0 0 10px #ffffff,
                         0 0 20px #e7c7ff;
        }

        /* AUTHOR NAME */
        .author {
            position: absolute;
            bottom: 39px;
            right: 38px;
            text-align: right;
            z-index: 3;
        }

        .author p {
            font-family: 'Montserrat', sans-serif;
            font-size: 9px;
            letter-spacing: 3px;
            color: #fce9f5;
            margin-bottom: 5px;
        }

        .author h2 {
            font-family: 'Cinzel', serif;
            font-size: 19px;
            font-weight: 600;
            letter-spacing: 3px;
            color: #ffffff;
            text-shadow: 1px 2px 8px #302044;
        }

    </style>
</head>

<body>

    <div class="book">

        <img src="/bookcover/coverapp/static/WhatsApp Image 2026-12-09 at 22.58.04.jpeg" alt="Purple and pink starry sky">

        <div class="overlay"></div>

        <div class="border"></div>

        <div class="top-text">
            WHERE CREATIVITY MEETS CODE<br>
                AND IDEAS BECOME REALITY
           
        </div>

        <div class="content">

            <h1>
                Dreaming<br>
                in Pixels
            </h1>

            <div class="divider">
                ✧ ── ✦ ── ✧
            </div>

            <p class="subtitle">
                EXPLORING THE CREATIVE WORLD<br>
                OF WEB DEVELOPMENT
            </p>

            <div class="divider">
                ⋆｡°✩
            </div>

            <p class="description">
                 A CREATIVE JOURNEY INTO TECHNOLOGY
            </p>

        </div>

    

        <!-- AUTHOR NAME -->
        <div class="author">
            <p>WRITTEN BY</p>
            <h2>KIRUTHIKA</h2>
        </div>

    </div>

</body>
</html>
```

## OUTPUT:
![alt text](cover.png)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
