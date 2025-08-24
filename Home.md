<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>黑曜石欢迎您</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=MedievalSharp&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            background: linear-gradient(135deg, #0c0c0c 0%, #1a1a1a 50%, #0c0c0c 100%);
            color: #c9c9c9;
            font-family: 'Cinzel', serif;
            line-height: 1.6;
            min-height: 100vh;
            padding-bottom: 50px;
            background-attachment: fixed;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        header {
            text-align: center;
            padding: 60px 0 30px;
            position: relative;
        }
        
        header::before, header::after {
            content: "";
            position: absolute;
            height: 2px;
            width: 40%;
            background: linear-gradient(90deg, transparent, #8a0303, transparent);
            top: 85%;
        }
        
        header::before {
            left: 0;
        }
        
        header::after {
            right: 0;
        }
        

        header h1 {
![黑曜石](https://github.com/user-attachments/assets/ea2ba3c5-df8c-401f-b07a-e51b678723b6)

            font-size: 4rem;
            margin-bottom: 15px;
            color: #8a0303;
            text-shadow: 0 0 10px rgba(138, 3, 3, 0.7);
            letter-spacing: 2px;
            font-family: 'MedievalSharp', cursive;
        }
        
        header p {
            font-size: 1.2rem;
            color: #a5a5a5;
            max-width: 600px;
            margin: 0 auto;
            font-style: italic;
        }
        
        .upload-section {
            background: rgba(20, 20, 20, 0.8);
            border: 1px solid #3d0000;
            border-radius: 8px;
            padding: 25px;
            margin: 30px auto;
            box-shadow: 0 0 15px rgba(138, 3, 3, 0.4);
            max-width: 800px;
            position: relative;
            overflow: hidden;
        }
        
        .upload-section::before {
            content: "";
            position: absolute;
            top: -10px;
            left: -10px;
            right: -10px;
            bottom: -10px;
            border: 1px solid #5d0000;
            border-radius: 12px;
            pointer-events: none;
            z-index: -1;
        }
        
        .upload-section h2 {
![黑曜石](https://github.com/user-attachments/assets/a3d9fd24-a128-4157-a8ee-92d35ac3cd5b)

            color: #8a0303;
            margin-bottom: 20px;
            text-align: center;
            font-size: 1.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .upload-area {
            border: 2px dashed #5d0000;
            border-radius: 8px;
            padding: 40px;
            text-align: center;
            margin-bottom: 20px;
            transition: all 0.3s;
            cursor: pointer;
            background: rgba(10, 10, 10, 0.5);
        }
        
        .upload-area:hover {
            background: rgba(30, 30, 30, 0.7);
            border-color: #8a0303;
        }
        
        .upload-area i {
            font-size: 50px;
            color: #5d0000;
            margin-bottom: 15px;
            transition: all 0.3s;
        }
        
        .upload-area:hover i {
            color: #8a0303;
        }
        
        .upload-text {
            font-size: 18px;
            color: #a5a5a5;
        }
        
        .upload-btn {
            display: block;
            width: 200px;
            margin: 20px auto 0;
            padding: 12px;
            background: linear-gradient(to bottom, #5d0000, #3d0000);
            color: #d4d4d4;
            border: 1px solid #3d0000;
            border-radius: 4px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-family: 'Cinzel', serif;
        }
        
        .upload-btn:hover {
            background: linear-gradient(to bottom, #8a0303, #5d0000);
            box-shadow: 0 0 10px rgba(138, 3, 3, 0.6);
        }
        
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }
        
        .gallery-item {
            position: relative;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
            transition: transform 0.3s, box-shadow 0.3s;
            height: 250px;
            border: 1px solid #3d0000;
        }
        
        .gallery-item:hover {
            transform: