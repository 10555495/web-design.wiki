<!DOCTYPE html>
<html>
    <head>
        <title>Dublin Health University</title>
        <link rel="stylesheet" href="../web design/css">
        <style>
            *{
    box-sizing: border-box;
}

body{
    font-family: 'Montserrat', sans-serif; 
    color: #1d1d1d;
    margin: 0;
}

/* GENERIC CLASSES */
.whiteBg{
    background-color: white;
}

.shadow{
    box-shadow: 0px 0px 4px 1px rgba(0, 0, 0, 0.45);
}

/* TEXT CLASSES */
.whiteText{
    color: white;
}

.blueText{
    color: #19346b;
}

.thinText{
    font-weight: 200;
}

.regularText{
    font-weight: 300;
}

.primaryText{
    font-weight: 400;
}

.boldText{
    font-weight: 600;
}

.uppercase{
    text-transform: uppercase;
}

/* DISPLAY CLASSES */
.floatLeft{
    float: left;
}

.floatRight{
    float: right;
}

.clearFix{
    clear: both;
}

.dInlineBlock{
    display: inline-block;
}

.clickable{
    cursor: pointer;
}

.card{
    border-radius: 8px;
    background: white;
    padding: 10px;
    max-height: 500px;
}

.card .card-header{
    position: sticky;
    z-index: 1;
    top: 10px;
    margin: 0px;
    font-size: 16px;
    margin-bottom: 10px;
}

.card .card-body{
    max-height: calc(100% - 40px);
    overflow: auto;
    text-align: justify;
    font-size: 14px;
}

.header{
    position: sticky;
    height: 100px;
    box-shadow: 0px 0px 4px 1px rgba(0, 0, 0, 0.45);
    top: 0px;
    z-index: 10;
}

.header .logo{
    height: 80px;
    width: 100px;
    margin: 10px 0;
    margin-left: 20px;
    background:image(logo.jpg)
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center left;
}

.header .navLinks{
    padding: 0px;
    margin: 0px;
    line-height: 100px;
}

.header .navLinks li{
    margin-right: 25px;
    font-size: 1.2rem;
}

.banner{
    height: 420px;
    background: url(logo.png);
    background-size:contain;
    background-position: bottom left;
    background-repeat: no-repeat;
    position: relative;
}

.banner .info{
    position: absolute;
    width: 50%;
    right: 0px;
    bottom: 0px;
    background-color: rgba(0,0,0,0.3);
    border-top-left-radius: 15px;
    padding: 10px;
}

div.row{
    display: flex;
    flex-wrap: wrap;
}

div.row div.col{
    flex-grow: 1;
    width: calc((100% - 60px)/3);
    margin: 15px 0;
    margin-left: 15px;
}

div.row div.col:nth-child(3){
    margin-right: 15px;
}
}

div.row{
    display: flex;
    flex-wrap: wrap;
}

div.row div.col{
    flex-grow: 1;
    width: calc((100% - 60px)/3);
    margin: 15px 0;
    margin-left: 15px;
}

div.row div.col:nth-child(3){
    margin-right: 15px;
}

.testimonialSection{
    margin: 15px;
    margin-top: 0px;
    text-align: center;
    padding: 25px 50px;
}

.testimonialSection ul{
    padding: 0px;
    list-style: none;
}

.testimonialSection ul li{
    display: inline-block;
    max-width: 100%;
    margin-top: 15px;
}

.testimonialSection ul li .avatar{
    height: 64px;
    width: 64px;
    margin: 15px auto;
    border-radius: 50%;
    background-image:image(students.jpg);
    background-size: contain;
    background-repeat: no-repeat;
    background-position: center;
}
        </style>
    </head>
    
    <body class="whiteBg">
        <div class="header whiteBg">
            <div class="floatLeft logo clickable"></div>
            <ul class="floatRight navLinks uppercase boldText blueText">
                <li class="dInlineBlock clickable">Home</li>
                <li class="dInlineBlock clickable">Contact Us</li>
                <li class="dInlineBlock clickable">About Us</li>
            </ul>
            <div class="clearFix"></div>
        </div>

        <div class="banner">
            <div class="dInlineBlock info whiteText">
                <h1 class="boldText">Dublin Health University</h1>
                <h2 class="boldText">DHU offers the best quality in health studies. We have highly qualified lecturers and the most modern health equipment in Ireland.</h2>
            </div>
        </div>

        <div class="row">
            <div class="col card shadow">
                <h2 class="boldText uppercase card-header">Nursing<hr></h2>
                <div class="thinText card-body">
                    <p>
                      The Master of Nursing component of this course requires completion of clinical placements which prepare graduates for professional practice. 
                    </p>
                    <p>
                      You will need to undertake more than 880 hours of clinical placements over your course of study and practice skills in the Dublin`s Helth University clinical laboratories and high-fidelity simulation wards.
                    </p>
                    <p>
                      During the final year of the course, you will complete a four-week clinical placement in an area in which you choose to specialise: pediatrics, mental health, high acuity, or clinical nursing. 
                    </p>
                </div>
                
            </div>
            <div class="col card shadow">
                <h2 class="boldText uppercase card-header">Physiotherapy<hr></h2>
                <div class="thinText card-body">
                    <p>
                      Physiotherapy is applied in the management of a wide variety of acute and chronic cardiopulmonary, neurological and musculoskeletal conditions, among patients across the lifespan. For example:  
                    </p>
                    <p>
                      Assess and treat neurological conditions such as Parkinson's disease, stroke, or movement disorders in children. 

                      Provide rehabilitation after acute or chronic injury. 
                      
                      Assist in recovery of normal function following surgery or childbirth. 
                      
                      It also plays a central role in the management and prevention of chronic conditions such as asthma, cardiovascular disease, diabetes and obesity.  
                    </p>
                    <p>
                      Physiotherapists work in many places, including private practice, sports facilities, schools and universities, public health organisations, community centres, aged-care facilities, workplaces and more.  
                    </p>
                </div>
            </div>
            <div class="col card shadow">
                <h2 class="boldText uppercase card-header">Psychology<hr></h2>
                <div class="thinText card-body">
                    <p>
                      Psychology is a fast-growing and exciting science. It helps to shape our understanding of how people perceive, think, feel, and interact with other humans, animals, and even artificial entities in our always changing and dynamic world.  
                    </p>
                    <p>
                      As a student in psychology, you will learn to ask, as well as how to answer, important questions about behavior. 
                    </p>
                    <p>
                      How does the brain store and retrieve memories? 

                      What plays a bigger role – nature or nurture? 
                      
                      Can psychology help cure dementia? 
                      
                      Why are some people prone to gambling and others not?  
                    </p> 
                </div>
        <div class="row">
            <div class="col card shadow">
                    <h2 class="boldText uppercase card-header">Odontology<hr></h2>
                    <div class="thinText card-body">
                    <p>Odontology studies the structure and diseases of teeth, also possible treatments, teeth surgery/removal and esthetics treatments, such as braces, whitening and veneers. Dublin Health University offers the best training in Ireland. 
                    </p>
                    <p>
                        The 5 years odontology degree covers all disciplines involved in the fields of dentistry and craniofacial, including molecular studies related to oral health and disease. 
                    </p>
                    <p>
                        In Dublin Health University we offer specialisations during the undergraduate program, such as Forensic dentistry or Advanced aesthetics. 
                    </p>
                </div>
            <div class="col card shadow">
                    <h2 class="boldText uppercase card-header">Medicine<hr></h2>
                    <div class="thinText card-body">
                     <p>
                       Premiere five years Medicine graduation. DHU has a patient-centred curriculum, our university is associated with three big hospitals in Dublin for training, in campus DHU also has a research development programm.   
                    </p>
                    <p>
                            During the early years of studying Medicine, students obtain a solid grounding in biomedical sciences. Next years students have focused on learning about abnormal bodily functions. To conclude the course, the final year of the degree students spent fully immersed in various clinical specialties on a rotational basis. 
                    </p>
                    <p>
                            DHU offers the most updated medical equipment and all the course is controlled by specialised doctors.   
                    </p>
                    </div>

            </div>
        </div>
        <div class="card shadow testimonialSection">
            <h2 class="card-header boldText uppercase">Testimonials</h2>
            <ul>
                <li class="card shadow">
                    <div>
                        <div class="avatar shadow"></div>
                        <h2 class="card-header">Mary McDonald</h1>
                        <p class="thinText">
                            I spent the most amazing four years in DHU, the university has the most qualified lecturers and updated technology to learn, and of course the most beatiful campus in Dublin. I graduated in DHU in 2015, same year I got first job as a nurse in the Mater Hospital, I was well qualified for the job and I am sure Dublin Health University made me the best nurse I could be.
                        </p>
                    </div>
                    
                </li>
            </ul>
        </div>
    </body>
    <h3>Open from <time>9:00am</time> to <time>6:00pm</time> Mon-Fri.</h3>
<i><b> Phone 1-800-555-5555 for appointments or any question</b></i><br>
76 Thomas Street<br>
Dublin 8<br>
</div>
</main>
<footer>
<small><i>Copyright &copy; 2022 Dublin Health University<br>
<a hfer="mailto:info@dhu.ie">contact: info@dhu.ie</a>
</i></small>
</footer>
</html>