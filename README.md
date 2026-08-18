# -<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ค้นหาสูตรอาหารตามสั่ง</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Sarabun', sans-serif;
        }

        body {
            background: linear-gradient(135deg, #fff9e6 0%, #fff3cd 100%);
            min-height: 100vh;
            padding: 20px;
            line-height: 1.8;
        }

        .search-container {
            max-width: 600px;
            margin: 30px auto;
            text-align: center;
        }

        .search-container h1 {
            color: #d62828;
            font-size: 2rem;
            margin-bottom: 20px;
        }

        .search-box {
            display: flex;
            gap: 10px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
            border-radius: 50px;
            overflow: hidden;
