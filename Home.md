<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>黑曜石帮 - Git主页</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary-color: #6e5494;
            --secondary-color: #4078c0;
            --dark-color: #24292e;
            --light-color: #f5f5f5;
            --success-color: #6cc644;
            --text-color: #333;
            --text-light: #888;
            --obsidian-color: #2a2552;
        }
        
        body {
            background-color: #f9f9f9;
            color: var(--text-color);
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* 导航栏样式 */
        header {
            background-color: var(--obsidian-color);
            color: white;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }
        
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 0;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
        }
        
        .logo i {
            margin-right: 10px;
            color: var(--success-color);
        }
        
        .nav-links {
            display: flex;
            list-style: none;
        }
        
        .nav-links li {
            margin-left: 30px;
        }
        
        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        .nav-links a:hover {
            color: var(--success-color);
        }
        
        /* 英雄区域样式 */
        .hero {
            padding: 80px 0;
            text-align: center;
            background: linear-gradient(135deg, var(--obsidian-color) 0%, #4a3b8a 100%);
            color: white;
            border-radius: 0 0 20px 20px;
            margin-bottom: 40px;
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
        }
        
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            opacity: 0.9;
        }
        
        .team-avatar {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 5px solid rgba(255, 255, 255, 0.3);
            margin: 0 auto 30px;
            overflow: hidden;
            background-color: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }
        
        .team-avatar i {
            font-size: 5rem;
            color: var(--obsidian-color);
        }
        
        .team-avatar::after {
            content: '黑曜石';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0, 0, 0, 0.7);
            color: white;
            padding: 5px;
            font-size: 1rem;
        }
        
        .btn {
            display: inline-block;
            padding: 12px 30px;
            background-color: white;
            color: var(--obsidian-color);
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            margin: 0 10px;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }
        
        .btn-outline {
            background-color: transparent;
            border: 2px solid white;
            color: white;
        }
        
        /* 内容区域样式 */
        section {
            padding: 60px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
            color: var(--dark-color);
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            position: relative;
            display: inline-block;
            padding-bottom: 15px;
        }
        
        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background-color: var(--secondary-color);
            border-radius: 2px;
        }
        
        /* 项目网格样式 */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .project-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: transform 0.3s;
        }
        
        .project-card:hover {
            transform: translateY(-10px);
        }
        
        .project-img {
            height: 200px;
            background-color: var(--primary-color);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            position: relative;
            overflow: hidden;
        }
        
        .project-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }
        
        .project-card:hover .project-img img {
            transform: scale(1.05);
        }
        
        .project-info {
            padding: 20px;
        }
        
        .project-info h3 {
            margin-bottom: 10px;
            color: var(--dark-color);
        }
        
        .project-info p {
            color: var(--text-light);
            margin-bottom: 15px;
        }
        
        .project-stats {
            display: flex;
            border-top: 1px solid #eee;
            padding: 15px 20px;
            color: var(--text-light);
        }
        
        .project-stats div {
            display: flex;
            align-items: center;
            margin-right: 15px;
        }
        
        .project-stats i {
            margin-right: 5px;
        }
        
        /* 技能部分样式 */
        .skills-container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
        }
        
        .skill {
            background-color: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            flex: 1 1 300px;
            max-width: 350px;
        }
        
        .skill h3 {
            color: var(--secondary-color);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }
        
        .skill h3 i {
            margin-right: 10px;
        }
        
        .skill-list {
            list-style: none;
        }
        
        .skill-list li {
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        .skill-bar {
            height: 8px;
            background-color: #eee;
            border-radius: 4px;
            margin-top: 5px;
        }
        
        .skill-progress {
            height: 100%;
            border-radius: 4px;
            background-color: var(--secondary-color);
        }
        
        /* 团队成员部分 */
        .team-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 30px;
        }
        
        .team-member {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            text-align: center;
            transition: transform 0.3s;
        }
        
        .team-member:hover {
            transform: translateY(-5px);
        }
        
        .member-img {
            height: 200px;
            background-color: #eee;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .member-img i {
            font-size: 5rem;
            color: var(--primary-color);
        }
        
        .member-info {
            padding: 20px;
        }
        
        .member-info h3 {
            margin-bottom: 5px;
            color: var(--dark-color);
        }
        
        .member-role {
            color: var(--primary-color);
            font-weight: 500;
            margin-bottom: 10px;
        }
        
        /* 联系部分样式 */
        .contact {
            background-color: var(--light-color);
            text-align: center;
        }
        
        .contact-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-top: 40px;
        }
        
        .contact-link {
            display: flex;
            align-items: center;
            padding: 15px 30px;
            background-color: white;
            border-radius: 10px;
            text-decoration: none;
            color: var(--text-color);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s;
        }
        
        .contact-link:hover {
            transform: translateY(-5px);
        }
        
        .contact-link i {
            font-size: 1.5rem;
            margin-right: 10px;
            color: var(--primary-color);
        }
        
        /* 页脚样式 */
        footer {
            background-color: var(--obsidian-color);
            color: white;
            padding: 40px 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .footer-logo {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 20px;
        }
        
        .footer-links {
            display: flex;
            list-style: none;
            margin-bottom: 30px;
        }
        
        .footer-links li {
            margin: 0 15px;
        }
        
        .footer-links a {
            color: white;
            text-decoration: none;
            transition: color 0.3s;
        }
        
        .footer-links a:hover {
            color: var(--success-color);
        }
        
        .copyright {
            opacity: 0.7;
            font-size: 0.9rem;
        }
        
        /* 响应式设计 */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .projects-grid, .team-container {
                grid-template-columns: 1fr;
            }
            
            .contact-links {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- 导航栏 -->
    <header>
        <div class="container">
            <nav>
                <div class="logo">
                    <i class="fab fa-git-alt"></i>
                    <span>黑曜石帮</span>
                </div>
                <ul class="nav-links">
                    <li><a href="#home">首页</a></li>
                    <li><a href="#projects">项目</a></li>
                    <li><a href="#team">团队成员</a></li>
                    <li><a href="#skills">技能</a></li>
                    <li><a href="#contact">联系我们</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- 英雄区域 -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <div class="team-avatar">
                    <i class="fas fa-users"></i>
                </div>
                <h1>黑曜石欢迎新朋友我们为你实现不可能</h1>
                <p>我们专注于构建现代化的Web应用，使用Git进行高效的版本控制和团队协作</p>
                <div class="hero-buttons">
                    <a href="#projects" class="btn">查看项目</a>
                    <a href="#contact" class="btn btn-outline">联系我们</a>
                </div>
            </div>
        </div>
    </section>

    <!-- 项目展示 -->
    <section id="projects">
        <div class="container">
            <div class="section-title">
                <h2>我们的项目</h2>
            </div>
            <div class="projects-grid">
                <!-- 项目1 -->
                <div class="project-card">
                    <div class="project-img">
                        <img src="https://images.unsplash.com/photo-1581276879432-15e50529f34b?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="代码仓库">
                    </div>
                    <div class="project-info">
                        <h3>JavaScript应用</h3>
                        <p>一个使用现代JavaScript构建的响应式Web应用，包含多种交互功能。</p>
                    </div>
                    <div class="project-stats">
                        <div><i class="fas fa-code-branch"></i> 24 commits</div>
                        <div><i class="fas fa-star"></i> 18 stars</div>
                    </div>
                </div>
                
                <!-- 项目2 -->
                <div class="project-card">
                    <div class="project-img">
                        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="React项目">
                    </div>
                    <div class="project-info">
                        <h3>React项目</h3>
                        <p>使用React和Redux构建的单页面应用，具有高度可扩展的架构。</p>
                    </div>
                    <div class="project-stats">
                        <div><i class="fas fa-code-branch"></i> 42 commits</div>
                        <div><i class="fas fa-star"></i> 32 stars</div>
                    </div>
                </div>
                
                <!-- 项目3 -->
                <div class="project-card">
                    <div class="project-img">
                        <img src="https://images.unsplash.com/photo-1460925895917-afdab827c52f?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=80" alt="响应式网站">
                    </div>
                    <div class="project-info">
                        <h3>响应式网站</h3>
                        <p>完全响应式的网站设计，适配从手机到桌面的各种设备屏幕。</p>
                    </div>
                    <div class="project-stats">
                        <div><i class="fas fa-code-branch"></i> 36 commits</div>
                        <div><i class="fas fa-star"></i> 25 stars</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 团队成员 -->
    <section id="team">
        <div class="container">
            <div class="section-title">
                <h2>我们的团队</h2>
            </div>
            <div class="team-container">
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="member-info">
                        <h3>张明</h3>
                        <p class="member-role">前端开发工程师</p>
                        <p>专注于React和Vue.js开发，拥有5年经验。</p>
                    </div>
                </div>
                
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="member-info">
                        <h3>李华</h3>
                        <p class="member-role">后端开发工程师</p>
                        <p>擅长Node.js和Python，数据库专家。</p>
                    </div>
                </div>
                
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="member-info">
                        <h3>王芳</h3>
                        <p class="member-role">UI/UX设计师</p>
                        <p>创造美观且用户友好的界面设计。</p>
                    </div>
                </div>
                
                <div class="team-member">
                    <div class="member-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="member-info">
                        <h3>刘伟</h3>
                        <p class="member-role">全栈开发工程师</p>
                        <p>从前端到后端，全能型技术专家。</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 技能部分 -->
    <section id="skills">
        <div class="container">
            <div class="section-title">
                <h2>我们的技能</h2>
            </div>
            <div class="skills-container">
                <div class="skill">
                    <h3><i class="fas fa-code"></i> 前端开发</h3>
                    <ul class="skill-list">
                        <li>
                            <span>HTML/CSS</span>
                            <span>95%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 95%"></div></div>
                        </li>
                        <li>
                            <span>JavaScript</span>
                            <span>90%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 90%"></div></div>
                        </li>
                        <li>
                            <span>React</span>
                            <span>85%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 85%"></div></div>
                        </li>
                    </ul>
                </div>
                
                <div class="skill">
                    <h3><i class="fas fa-tools"></i> 开发工具</h3>
                    <ul class="skill-list">
                        <li>
                            <span>Git</span>
                            <span>98%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 98%"></div></div>
                        </li>
                        <li>
                            <span>VS Code</span>
                            <span>92%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 92%"></div></div>
                        </li>
                        <li>
                            <span>Webpack</span>
                            <span>80%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 80%"></div></div>
                        </li>
                    </ul>
                </div>
                
                <div class="skill">
                    <h3><i class="fas fa-server"></i> 后端知识</h3>
                    <ul class="skill-list">
                        <li>
                            <span>Node.js</span>
                            <span>75%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 75%"></div></div>
                        </li>
                        <li>
                            <span>Express</span>
                            <span>70%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 70%"></div></div>
                        </li>
                        <li>
                            <span>MongoDB</span>
                            <span>65%</span>
                            <div class="skill-bar"><div class="skill-progress" style="width: 65%"></div></div>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 联系部分 -->
    <section id="contact" class="contact">
        <div class="container">
            <div class="section-title">
                <h2>联系我们</h2>
            </div>
            <p>如果您对我们的工作感兴趣，欢迎致电</p>
            <div class="contact-links">
                <a href="#" class="contact-link">
                    <i class="fab fa-github"></i>
                    <span>GitHub</span>
                </a>
                <a href="#" class="contact-link">
                    <i class="fab fa-linkedin"></i>
                    <span>LinkedIn</span>
                </a>
                <a href="#" class="contact-link">
                    <i class="fas fa-envelope"></i>
                    <span>Email</span>
                </a>
                <a href="#" class="contact-link">
                    <i class="fab fa-twitter"></i>
                    <span>Twitter</span>
                </a>
            </div>
        </div>
    </section>

    <!-- 页脚 -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">
                    <i class="fab fa-git-alt"></i> 黑曜石团队
                </div>
                <ul class="footer-links">
                    <li><a href="#home">首页</a></li>
                    <li><a href="#projects">项目</a></li>
                    <li><a href="#team">团队成员</a></li>
                    <li><a href="#skills">技能</a></li>
                    <li><a href="#contact">联系</a></li>
                </ul>
                <p class="copyright">&copy; 2023 黑曜石帮. 所有权利保留.</p>
            </div>
        </div>
    </footer>

    <script>
        // 简单的滚动效果
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>