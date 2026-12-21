---
layout: page
# title: AMI Lab
subtitle: <b>A</b>ug<b>M</b>ented <b>I</b>ntelligence  Laboratory
published: true
---


<div class="slider-container" style="position: relative; overflow: hidden;">
  <div id="slider" style="display: flex; transition: transform 0.5s ease;">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/2605_AMI.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/Korea-GermanyWorkshop1.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI2025_07.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI2025_01.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI2025_04.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI2025_03.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI2025_02.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI2025_08.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI2025_09.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/ICIPW2025.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/202505_1.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/AAAI25_2.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/AAAI25_4.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/ICIP_2024.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI6.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI3.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/MICCAI1.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/KCCV2024.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/CVPR24_1.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/CVPR24_3.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/CVPR24_4.jpg">
    <img src="https://raw.githubusercontent.com/ailabkhu/ailabkhu.github.io/master/img/photo/CVPR24_5.jpg">
  </div>

  <!-- 좌우 버튼 -->
<button class="prev" onclick="moveSlide(-1)">&#10094;</button>
<button class="next" onclick="moveSlide(1)">&#10095;</button>


</div>

<style>
.slider-container {
  position: relative;
  width: 800px;
  height: 500px;
  margin: auto;
  overflow: hidden;
}
#slider {
  display: flex;
  transition: transform 0.5s ease;
  width: 100%;
}
#slider img {
  width: 800px;
  height: 500px;
  object-fit: cover;
  object-position: center;
  flex-shrink: 0;
}

.prev, .next {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background:rgba(153, 15, 24, 0.3); /* 반투명 검정 */
  border: none;
  font-size: 1.8rem;
  font-weight: bold;
  color: white; /* 화살표는 흰색 */
  cursor: pointer;
  padding: 0rem 0.83rem;
  border-radius: 50%;
  transition: all 0.3s ease;
  box-shadow: 0 4px 8px rgba(0,0,0,0.3); /* 부드러운 그림자 */
  backdrop-filter: blur(5px); /* 배경 흐림 */
}

.prev:hover, .next:hover {
  background: rgba(153, 15, 24, 0.6); /* hover 시 좀 더 진하게 */
  transform: translateY(-50%) scale(1.1); /* hover 시 약간 커짐 */
}

.prev { left: 10px; }
.next { right: 10px; }

/* 동그라미 표시 */
#dots {
  text-align: center;
  margin-top: 20px;
}
#dots span {
  cursor: pointer;
  font-size: 2rem;
  margin: 0 5px;
}
@media (max-width: 1000px) {
  .slider-container {
    width: 450px;
    height: 300px;
  }
  #slider img {
    width: 450px;
    height: 300px;
    object-fit: cover;
    object-position: center;
  }
  .prev, .next {
    font-size: 1.5rem;
    padding: 0.4rem 0.6rem;
  }
}

@media (max-width: 600px) {
  .slider-container {
    width: 300px;
    height: 200px;
  }
  #slider img {
    width: 300px;
    height: 200px;
    object-fit: cover;
    object-position: center;
  }
  .prev, .next {
    font-size: 1.2rem;
    padding: 0.3rem 0.5rem;
  }
}

</style>


<!-- slider.js 불러오기 -->
<script src="/assets/js/slider.js"></script>
Welcome to **AMI Lab** at **Kyung Hee University**!             
At AMI Lab, Augmented Intelligence represents our vision of developing AI that truly enhances human capability.
We pursue AI research for humanity-technology that is explainable, trustworthy, and deeply aligned with human understanding.       

### Research Focus:                 
Key Technologies: Explainability, Trustworthy AI, Human-level Understanding, Agentic AI, Vision-Language Models                                   
Applications: Long Video Understanding, Surgical AI, Medical AI, Space AI, Robotics

### Our Mission:           
Contribute to the community: We value contribution over competition.                              
Grow together: We believe research moves forward when people support one another.                  

### Join Us                
We are actively seeking talented and self-motivated students (Undergraduate interns, M.S., Ph.D.).                    
If you are passionate about building AI for humanity, AMI Lab welcomes you!                            
Please feel free to contacy by email (st.kim@khu.ac.kr) with a brief introduction and your research interests.            


### Recent News
<hr>
- Dec. 2027 One paper got accepted to **ICLR 2027**! Congrats Huy! 
- Sep. 2026 Two papers got accepted to **NeurIPS 2026**! Congrats Minkuk, Eunki, Hyeon Bae!
- Sep. 2026 Minkuk is at University of Illinois Urbana-Champaign for six months as a visiting scholar.
- Aug. 2026 Ka Young completed her MS program and she will start a PhD journey at TU Munich! Congrats! 
- Jun. 2026 Two papers got accepted to **ECCV 2026**! Congrats Minkuk, Suyong, Youngtae!
- Jun. 2026 One paper got accepted to **Scientific Reports (IF: 4.9, JCR IF Rank 14.4%)**! Congrats Soyoun, Youngseob, SAM!
- Jun. 2026 One paper got accepted to **International Journal of Computer Assisted Radiology and Surgery (IF: 2.8, JCR IF Rank 20.7%)**!
- May 2026 One paper got accepted to **MICCAI 2026 (Early Accept)**! 
- May 2026 One paper got accepted to **IEEE Transactions on Industrial Informatics (IF: 9.8, JCR IF Rank 6.2%)**!
- Feb. 2026 One paper got accepted to **CVPR 2026**! 
- Feb. 2026 Two papers got accepted to **Medical Image Analysis (IF: 14.0, JCR IF Rank 1.6%)**! 
- Feb. 2026 One paper got accepted to **MIDL 2026**! Congrats SAM!
- Feb. 2026 One paper got accepted to **IPCAI 2026**! Congrats Ka Young, Eunki!
- Feb. 2026 Kayoung is at TU Munich (CAMP Chair) for four months as a visiting scholar.
- Feb. 2026 One MICCAI 2026 workshop got accepted. Prof. Seong Tae Kim will serve as Co-Chair of [GRAIL (Workshop on GRaphs in biomedicAl Image anaLysis)](https://grail-miccai.github.io/) 
- Feb. 2026 Prof. Seong Tae Kim will serve as an Area Chair of **MICCAI 2026**!
- Jan. 2026 One paper got accepted to **IEEE Transactions on Dependable and Secure Computing (IF: 7.5, JCR IF Rank 5%)**! Congrats Sam!


#Explainable AI #Reliable AI #Responsible AI #Multimodal AI #Surgical AI
