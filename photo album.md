HTML
<!DOCTYPE html>
<html lang="en">
<head>
   <title>Cold Ashby Bowls Club - Honours Carousel</title>
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1">
   <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
   <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
   <style>
      body {
         margin: 0;
         padding: 0;
      }

      .carousel-container {
         max-width: 80vw;
         margin: 40px auto;
         padding: 0 10px;
      }

      .carousel {
         border-radius: 1rem;
         overflow: hidden;
         box-shadow: 0 4px 24px rgba(0, 0, 0, 0.12);
         border: 10px solid #0d6efd;
      }

      .carousel-inner img {
         width: 50vw;
         height: 600px;
         object-fit: cover;
         object-position: center top;
         border-radius: 1rem;
         display: block;
         margin: 0 auto;
      }

      .carousel-caption {
         border-radius: 1em;
         padding: 0.9em 1.2em;
         background: rgba(0, 0, 0, 0.55);
         color: #fff;
         font-weight: bold;
         left: 50%;
         transform: translateX(-50%);
         width: 80%;
         max-width: 540px;
         bottom: 1.5em;
         text-align: center;
         position: absolute;
      }

      .carousel-caption h3 {
         font-size: 1.4rem;
         margin-bottom: 0.35rem;
         text-align: center;
      }

      .carousel-caption p {
         margin-bottom: 0;
         line-height: 1.35;
      }

      .carousel-caption h3,
      .carousel-caption p {
         text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.85);
      }

      @media (max-width: 650px) {
         .carousel-container {
            max-width: 100vw;
            margin: 10px auto;
            padding: 0;
         }

         .carousel-inner img {
            width: 100%;
            height: 420px;
            border-radius: 1rem;
         }

         .carousel-caption {
            width: 90%;
            bottom: 1em;
            padding: 0.7em 1em;
         }

         .carousel-caption h3 {
            font-size: 1.15rem;
         }
      }
   </style>
</head>
<body>
   <div class="carousel-container">
      <div id="demo" class="carousel slide" data-bs-ride="carousel">
         <div class="carousel-inner">
            <!-- 2025 -->
            <div class="carousel-item active">
               <img src="https://live.staticflickr.com/65535/54944060394_7e284665c9_z.jpg" alt="2025 Club Member of the Year">
               <div class="carousel-caption">
                  <h3>2025 Club Member of the Year</h3>
                  <p>Michael Rogerson</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54952966676_cf274be620_z.jpg" alt="2025 Men's Singles Champion">
               <div class="carousel-caption">
                  <h3>2025 Men's Singles Champion</h3>
                  <p>Ollie Reynolds</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54953139913_1150b5509c_z.jpg" alt="2025 Men's Singles Runner-Up">
               <div class="carousel-caption">
                  <h3>2025 Men's Singles Runner-Up</h3>
                  <p>Rick Singleton</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54952050632_27b9da37bf_z.jpg" alt="2025 Open Singles Winner">
               <div class="carousel-caption">
                  <h3>2025 Open Singles Winner</h3>
                  <p>David Smith</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54952932731_318617ec18_z.jpg" alt="2025 Open Singles Runner-Up">
               <div class="carousel-caption">
                  <h3>2025 Open Singles Runner-Up</h3>
                  <p>Rick Singleton</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54953105928_09bae0277e_z.jpg" alt="2025 Triples Winners">
               <div class="carousel-caption">
                  <h3>2025 Triples Winners</h3>
                  <p>Stuart Mitchell<br>Graham Ballinger<br>Damian Pidgeon</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54952191458_bfc649c007_z.jpg" alt="2025 Triples Runners-Up">
               <div class="carousel-caption">
                  <h3>2025 Triples Runners-Up</h3>
                  <p>Dean Amos<br>Chris Brown<br>Roger Miller</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54952232964_ab89e16b5f_z.jpg" alt="2025 Mixed Fours Winners">
               <div class="carousel-caption">
                  <h3>2025 Mixed Fours Winners</h3>
                  <p>Emily Reynolds<br>Robert Carpenter<br>Lesley Singleton<br>Graham Ballinger</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54952140038_afe3a71cb8_z.jpg" alt="2025 Mixed Fours Runners-Up">
               <div class="carousel-caption">
                  <h3>2025 Mixed Fours Runners-Up</h3>
                  <p>Dean Amos<br>Rebecca Girling<br>Ollie Reynolds<br>Gerry Kimbell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54950971327_c38a8d7ea4_z.jpg" alt="2025 Aussie Rules Winners">
               <div class="carousel-caption">
                  <h3>2025 Aussie Rules Winners</h3>
                  <p>David Smith<br>Stuart Mitchell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54951852526_fdfb001555_z.jpg" alt="2025 Aussie Rules Runners-Up">
               <div class="carousel-caption">
                  <h3>2025 Aussie Rules Runners-Up</h3>
                  <p>Damian Pidgeon<br>Gareth O'Neill</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54959242476_4946c6ba1d_z.jpg" alt="2025 Club Photo 11">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54959242481_d71b422c63_z.jpg" alt="2025 Club Photo 9">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54958350892_4a63e378e8_z.jpg" alt="2025 Club Photo 8">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54959488799_55f34721ae_z.jpg" alt="2025 Club Photo 7">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54959544875_438314126c_z.jpg" alt="2025 Club Photo 6">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54959417863_6a92a57516_z.jpg" alt="2025 Club Photo 5">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54958350857_a799cf3578_z.jpg" alt="2025 Club Photo 4">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54959544850_99bc99c28c_z.jpg" alt="2025 Club Photo 3">
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54958350862_7ab2645d58_z.jpg" alt="2025 Club Photo 1">
            </div>

            <!-- 2025 -->
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54944060394_7e284665c9_b.jpg" alt="2025 Club Member of the Year">
               <div class="carousel-caption">
                  <h3>2025 Club Member of the Year</h3>
                  <p>Michael Rogerson</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54952966676_cf274be620_b.jpg" alt="2025 Men's Singles Champion">
               <div class="carousel-caption">
                  <h3>2025 Men's Singles Champion</h3>
                  <p>Ollie Reynolds</p>
               </div>
            </div>

            <!-- 2024 -->
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54185556948_f54077ca9c_n.jpg" alt="2024 Member of the Year">
               <div class="carousel-caption">
                  <h3>2024 Member of the Year</h3>
                  <p>Rick Singleton</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54182920794_166af9e3f6_n.jpg" alt="2024 Men's Singles Champion">
               <div class="carousel-caption">
                  <h3>2024 Men's Singles Champion</h3>
                  <p>Damian Pidgeon</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54183647479_14e25458db_m.jpg" alt="2024 Men's Singles Runner-Up">
               <div class="carousel-caption">
                  <h3>2024 Men's Singles Runner-Up</h3>
                  <p>David Smith</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54182793743_b060e20e09_m.jpg" alt="2024 Open Singles Champion">
               <div class="carousel-caption">
                  <h3>2024 Open Singles Champion</h3>
                  <p>Chris Brown</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54182811354_dbe787dc70_m.jpg" alt="2024 Open Singles Runner-Up">
               <div class="carousel-caption">
                  <h3>2024 Open Singles Runner-Up</h3>
                  <p>Lesley Singleton</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54190407181_df0c7e4a76_m.jpg" alt="2024 Men's Doubles Champions">
               <div class="carousel-caption">
                  <h3>2024 Men's Doubles Champions</h3>
                  <p>Damian Pidgeon<br>Stuart Mitchell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54190847115_384e37b927_m.jpg" alt="2024 Men's Doubles Runners-Up">
               <div class="carousel-caption">
                  <h3>2024 Men's Doubles Runners-Up</h3>
                  <p>Graham Ballinger<br>Rick Singleton</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54190848160_83af09c2c1_m.jpg" alt="2024 Triples Cup Champions">
               <div class="carousel-caption">
                  <h3>2024 Triples Cup Champions</h3>
                  <p>Harry Copson<br>Gareth O'Neill<br>Gerry Kimbell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54184490771_4dc3d2f822_m.jpg" alt="2024 Triples Cup Runners-Up">
               <div class="carousel-caption">
                  <h3>2024 Triples Cup Runners-Up</h3>
                  <p>Lesley Singleton<br>Rick Singleton<br>Roger Miller</p>
               </div>
            </div>

            <!-- 2023 -->
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789342735_f04c29f749_n.jpg" alt="2023 Member of the Year">
               <div class="carousel-caption">
                  <h3>2023 Member of the Year</h3>
                  <p>Robert Carpenter</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789006346_5dba7abcb4_w.jpg" alt="2023 Men's Singles Champion">
               <div class="carousel-caption">
                  <h3>2023 Men's Singles Champion</h3>
                  <p>Rick Singleton</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789247429_b465673da9_w.jpg" alt="2023 Men's Singles Runner-Up">
               <div class="carousel-caption">
                  <h3>2023 Men's Singles Runner-Up</h3>
                  <p>David Smith</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789342690_cfeb8971ec_w.jpg" alt="2023 Men's Pairs Champions">
               <div class="carousel-caption">
                  <h3>2023 Men's Pairs Champions</h3>
                  <p>Rick Singleton<br>Michael Rogerson</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789342685_2bbbd6ccbf_w.jpg" alt="2023 Mixed Triples Cup Champions">
               <div class="carousel-caption">
                  <h3>2023 Mixed Triples Cup Champions</h3>
                  <p>Pedro Owen<br>Graham Ballinger<br>Lesley Singleton</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789247464_aa2691ffa7_w.jpg" alt="2023 Mixed Triples Cup Runners-Up">
               <div class="carousel-caption">
                  <h3>2023 Mixed Triples Cup Runners-Up</h3>
                  <p>Isobel Bromley<br>Stan Sharpley<br>Gerry Kimbell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789006341_7db29ff7c6_w.jpg" alt="2023 Mixed Fours Champions">
               <div class="carousel-caption">
                  <h3>2023 Mixed Fours Champions</h3>
                  <p>Louise Wright<br>Stan Sharpley<br>Roger Miller<br>Guest</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789247434_c9c5bb0a07_w.jpg" alt="2023 Mixed Fours Runners-Up">
               <div class="carousel-caption">
                  <h3>2023 Mixed Fours Runners-Up</h3>
                  <p>Rick Singleton<br>Emily Reynolds<br>Oliver Reynolds<br>Chris Brown</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789266218_3ea27c9825_w.jpg" alt="2023 Clubhouse Cup Champions">
               <div class="carousel-caption">
                  <h3>2023 Clubhouse Cup Champions</h3>
                  <p>Malcolm Payne<br>Stan Sharpley<br>Graham Ballinger</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789342720_9222746a8b_w.jpg" alt="2023 Clubhouse Cup Runners-Up">
               <div class="carousel-caption">
                  <h3>2023 Clubhouse Cup Runners-Up</h3>
                  <p>Ken Ballinger<br>Michael Rogerson<br>Isobel Bromley</p>
               </div>
            </div>

            <!-- 2022 -->
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54788928066_05c0e73596_w.jpg" alt="2022 Men's Singles Champion">
               <div class="carousel-caption">
                  <h3>2022 Men's Singles Champion</h3>
                  <p>Gerry Kimbell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54788089132_046f1818db_w.jpg" alt="2022 Men's Singles Runner-Up">
               <div class="carousel-caption">
                  <h3>2022 Men's Singles Runner-Up</h3>
                  <p>Graham Ballinger</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54788089247_2f732644c7_w.jpg" alt="2022 Men's Pairs Champions">
               <div class="carousel-caption">
                  <h3>2022 Men's Pairs Champions</h3>
                  <p>Tony Griffiths<br>Graham Ballinger</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789187468_2174bb2657_w.jpg" alt="2022 Mixed Pairs Champions">
               <div class="carousel-caption">
                  <h3>2022 Mixed Pairs Champions</h3>
                  <p>Louise Wright<br>Guy Russell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54788928096_f7c7b63e92_w.jpg" alt="2022 Mixed Pairs Runners-Up">
               <div class="carousel-caption">
                  <h3>2022 Mixed Pairs Runners-Up</h3>
                  <p>Harry Copson<br>Graham Ballinger</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789263920_2e0736fecb_w.jpg" alt="2022 Clubhouse Cup Champions">
               <div class="carousel-caption">
                  <h3>2022 Clubhouse Cup Champions</h3>
                  <p>Isobel Bromley<br>Ollie Reynolds<br>Stan Sharpley<br>Gerry Kimbell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789264035_3f089ee5c0_w.jpg" alt="2022 Clubhouse Cup Runners-Up">
               <div class="carousel-caption">
                  <h3>2022 Clubhouse Cup Runners-Up</h3>
                  <p>Malcolm Evans<br>Harry Copson<br>Louise Wright</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789187373_7b6986fa0c_w.jpg" alt="2022 Triples Cup Champions">
               <div class="carousel-caption">
                  <h3>2022 Triples Cup Champions</h3>
                  <p>Louise Wright<br>Robert Carpenter<br>Colin Bromley</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789264075_1f0396f050_w.jpg" alt="2022 Triples Cup Runners-Up">
               <div class="carousel-caption">
                  <h3>2022 Triples Cup Runners-Up</h3>
                  <p>Isobel Bromley<br>Trevor Wright</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789264110_32527cddbe_w.jpg" alt="2022 Mixed Fours Champions">
               <div class="carousel-caption">
                  <h3>2022 Mixed Fours Champions</h3>
                  <p>Tony Griffiths<br>Graham Ballinger<br>Gerry Kimbell<br>Frances Stacey</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789187438_f75d291398_w.jpg" alt="2022 Mixed Fours Runners-Up">
               <div class="carousel-caption">
                  <h3>2022 Mixed Fours Runners-Up</h3>
                  <p>Trevor Wright<br>Harry Copson<br>Isobel Bromley<br>Matt Hobbs</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789264055_031d2fb7c2_w.jpg" alt="2022 Aussie Rules Champions">
               <div class="carousel-caption">
                  <h3>2022 Aussie Rules Champions</h3>
                  <p>Louise Wright<br>Trevor Wright</p>
               </div>
            </div>

            <!-- 2019 -->
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54787912237_2be72de945_w.jpg" alt="2019 Men's Singles Champion">
               <div class="carousel-caption">
                  <h3>2019 Men's Singles Champion</h3>
                  <p>Roger Miller</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789008893_4f0558f388_w.jpg" alt="2019 Men's Doubles Champions">
               <div class="carousel-caption">
                  <h3>2019 Men's Doubles Champions</h3>
                  <p>Colin Green<br>Michael Rogerson</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789085360_399070897b_w.jpg" alt="2019 Ladies Singles Runner-Up">
               <div class="carousel-caption">
                  <h3>2019 Ladies Singles Runner-Up</h3>
                  <p>Tina Miller</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789008963_577b2c277e_w.jpg" alt="2019 Ladies Doubles Winners">
               <div class="carousel-caption">
                  <h3>2019 Ladies Doubles Winners</h3>
                  <p>Gillian Russell-Perkins<br>Louise Wright</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54787912267_1a12500b8e_w.jpg" alt="2019 Mixed Pairs Champions">
               <div class="carousel-caption">
                  <h3>2019 Mixed Pairs Champions</h3>
                  <p>Gillian Russell-Perkins<br>Colin Green</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54789085650_5d06e2df89_w.jpg" alt="2019 Club Member of the Year">
               <div class="carousel-caption">
                  <h3>2019 Club Member of the Year</h3>
                  <p>Gerry Kimbell</p>
               </div>
            </div>
            <div class="carousel-item">
               <img src="https://live.staticflickr.com/65535/54788990244_ebe9977750_w.jpg" alt="2019 Mixed Triples Champions">
               <div class="carousel-caption">
                  <h3>2019 Mixed Triples Champions</h3>
                  <p>Gillian Russell-Perkins<br>Matt Hobbs<br>Colin Bromley</p>
               </div>
            </div>
         </div>

         <button class="carousel-control-prev" type="button" data-bs-target="#demo" data-bs-slide="prev">
            <span class="carousel-control-prev-icon" aria-hidden="true"></span>
            <span class="visually-hidden">Previous</span>
         </button>
         <button class="carousel-control-next" type="button" data-bs-target="#demo" data-bs-slide="next">
            <span class="carousel-control-next-icon" aria-hidden="true"></span>
            <span class="visually-hidden">Next</span>
         </button>
      </div>
   </div>
</body>
</html>
