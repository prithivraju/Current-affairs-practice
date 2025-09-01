# Current-affairs-practice
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>August 2025: Banking & Current Affairs Mains Mock Quiz</title>
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif; line-height: 1.6; margin: 0; padding: 20px; background-color: #f4f7f6; color: #333; }
        .container { max-width: 800px; margin: auto; background: #fff; padding: 25px; border-radius: 10px; box-shadow: 0 0 15px rgba(0,0,0,0.05); }
        h1, h2 { text-align: center; color: #2c3e50; }
        .instructions { background-color: #eaf4ff; border-left: 5px solid #007bff; padding: 15px; margin-bottom: 20px; border-radius: 5px; }
        
        #start-container { text-align: center; }
        .start-btn { padding: 15px 30px; font-size: 20px; color: #fff; background-color: #007bff; border: none; border-radius: 5px; cursor: pointer; transition: background-color 0.3s; }
        .start-btn:hover { background-color: #0056b3; }

        #quiz-container { display: none; }

        #timer {
            position: fixed; top: 20px; right: 20px; background-color: #2c3e50; color: #fff;
            padding: 10px 20px; border-radius: 5px; font-size: 1.2em; font-weight: bold;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2); z-index: 1000; display: none;
        }

        .question-block { margin-bottom: 25px; padding-bottom: 15px; border-bottom: 1px solid #eee; }
        .question-block p { font-weight: bold; margin-bottom: 10px; }
        .options div { margin-bottom: 8px; }
        label { margin-left: 10px; cursor: pointer; display: inline-block; padding: 2px 5px; border-radius: 3px; }
        
        .submit-btn { display: block; width: 100%; padding: 15px; font-size: 18px; color: #fff; background-color: #28a745;
            border: none; border-radius: 5px; cursor: pointer; margin-top: 20px; }
        .submit-btn:hover { background-color: #218838; }
        .submit-btn:disabled { background-color: #aaa; cursor: not-allowed; }
        
        #results { margin-top: 30px; padding: 20px; border-radius: 5px; background-color: #f8f9fa; text-align: center; font-size: 1.1em; }
        
        .correct-answer { background-color: #d4edda; color: #155724; font-weight: bold; }
        .user-incorrect-choice { background-color: #f8d7da; color: #721c24; font-weight: bold; text-decoration: line-through; }
    </style>
</head>
<body>

    <div class="container">
        <h1>August 2025: Banking & Current Affairs Mains Mock Quiz</h1>
        
        <div id="start-container">
            <div class="instructions">
                <p><strong>Quiz Rules:</strong></p>
                <ul>
                    <li>You will have <strong>20 minutes</strong> to complete 50 questions.</li>
                    <li>Marking Scheme: <strong>+1</strong> for correct, <strong>-0.25</strong> for incorrect.</li>
                    <li>The quiz will be submitted automatically when the timer ends.</li>
                </ul>
            </div>
            <button class="start-btn" id="startButton">Start Quiz</button>
        </div>

        <div id="quiz-container">
            <div id="timer">20:00</div>
            <form id="quizForm"></form>
            <button class="submit-btn" id="submitButton">Submit Quiz</button>
        </div>

        <div id="results"></div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const quizData = [
                { question: `1. Under the "Pradhan Mantri Awas Yojana Urban 2.0 (PMAY-U 2.0)", the Ministry of Housing and Urban Affairs (MoHUA) recently approved additional houses. Which of the following statements is/are correct in this context?<br>I. An additional 1.47 lakh pucca houses were approved in 14 States/UTs.<br>II. The total number of houses sanctioned under PMAY-U 2.0 is now 8.56 lakh.<br>III. The scheme is being implemented through four verticals: BLC, AHP, ARH, and ISS.`, options: ["Only I", "Only I and II", "Only II and III", "Only I and III", "All I, II, and III"], answer: "E" },
                { question: `2. The Reserve Bank of India (RBI) has issued its final co-lending norms, effective from January 1, 2026. Which of the following is an INCORRECT provision of these new norms?`, options: ["All commercial banks (excluding SFBs), FIs, and NBFCs can participate as co-lenders.", "Each participating lender must retain at least 10% of the individual loan on its books.", "The originating entity may provide a default loss guarantee of up to 10% of the outstanding loans.", "The originating entity must transfer the loan share to the co-lending partner within 15 days of disbursement.", "The norms aim to enhance flexibility and diversify lending access."], answer: "C" },
                { question: `3. According to the data released by the National Statistical Office (NSO) for July 2025, what was India's retail inflation based on the Consumer Price Index (CPI)?`, options: ["2.10%", "1.55%", "-1.76%", "2.05%", "1.18%"], answer: "B" },
                { question: `4. The Union Cabinet has approved the "Multidisciplinary Education and Research Improvement in Technical Education (MERITE)" scheme. What is the total financial outlay for this scheme, and what is the contribution from the World Bank?`, options: ["₹2,100 crore outlay, with ₹1,050 crore from the World Bank.", "₹4,200 crore outlay, with ₹2,100 crore from the World Bank.", "₹5,000 crore outlay, with ₹2,500 crore from the World Bank.", "₹4,200 crore outlay, with ₹4,200 crore from the World Bank.", "₹3,500 crore outlay, with ₹1,750 crore from the World Bank."], answer: "B" },
                { question: `5. The National Payments Corporation of India (NPCI) has decided to discontinue UPI person-to-person (P2P) "collect" requests from October 1, 2025. What is the primary reason for this move?`, options: ["To promote QR code-based payments.", "To reduce the server load on UPI platforms.", "To curb the rising instances of online payment frauds.", "To simplify the user interface of payment apps.", "To increase the transaction limits for direct payments."], answer: "C" },
                { question: `6. The Government of India will announce support measures under the proposed "Export Promotion Mission." What are the two broad categories under which this ₹2,250 crore mission is divided?`, options: ["ATMANIRBHAR and VIKSIT", "NIRYAT BANDHU and VYAPAR MITRA", "UDDYAM and KAUSHAL", "NIRYAT PROTSAHAN and NIRYAT DISHA", "BHARAT EXPORT and GLOBAL REACH"], answer: "D" },
                { question: `7. The Securities and Exchange Board of India (SEBI) has proposed a single-window gateway named "SWAGAT-FI". As per the proposal, the review and fee-payment cycle for registrations and KYC updates will be extended to what period for eligible investors?`, options: ["3 years", "5 years", "7 years", "10 years", "12 years"], answer: "D" },
                { question: `8. The Centre has added "forest fire management" as a new category of job work under the Mahatma Gandhi National Rural Employment Guarantee Act (MNREGA), 2005. This new category aligns with which of MGNREGA's broader objectives?`, options: ["Rural infrastructure development only.", "Asset creation, environmental sustainability, and enhanced livelihoods.", "Providing only skilled manual work to rural households.", "Ensuring a 50:50 labour-to-material ratio.", "Focusing exclusively on individual assets for vulnerable sections."], answer: "B" },
                { question: `9. As per the RBI's directive effective January 1, 2026, what is the penalty a bank must pay for each day of delay in settling claims related to a safe deposit locker of a deceased customer?`, options: ["₹1,000 per day", "₹2,500 per day", "₹5,000 per day", "₹7,500 per day", "₹10,000 per day"], answer: "C" },
                { question: `10. India's annual defence production reached a record high in FY 2024-25. What was the value of this production, and what was the percentage contribution of the private sector?`, options: ["₹1.27 lakh crore; 21%", "₹1,50,590 crore; 23%", "₹79,071 crore; 18%", "₹1,50,590 crore; 77%", "₹1.27 lakh crore; 23%"], answer: "B" },
                { question: `11. The Central Government announced the digital transfer of a crop insurance claim amount under the Pradhan Mantri Fasal Bima Yojana (PMFBY). How much of this amount was allocated to farmers in Madhya Pradesh?`, options: ["₹1,121 crore", "₹773 crore", "₹150 crore", "₹3,200 crore", "₹1,156 crore"], answer: "E" },
                { question: `12. The RBI received a report from its committee on the 'Responsible and Ethical Enablement of Artificial Intelligence (FREE-AI)' in the financial sector. Who headed this committee?`, options: ["T. Rabi Sankar", "Sanjay Malhotra", "Professor Pushpak Bhattacharyya", "Nitesh Kumar Mishra", "Punya Salila Srivastava"], answer: "C" },
                { question: `13. The Union Cabinet approved 4 new projects under the 'India Semiconductor Mission (ISM)'. These projects will be set up in which of the following states/regions?`, options: ["Gujarat, Assam, and Uttar Pradesh", "Karnataka, Telangana, and Maharashtra", "Odisha, Punjab, and Andhra Pradesh", "Tamil Nadu, Kerala, and Haryana", "Odisha, Gujarat, and Assam"], answer: "C" },
                { question: `14. The RBI has decided on the transition of the Cheque Truncation System (CTS) to continuous clearing. In Phase 2, starting January 3, 2026, what will be the item expiry time for cheques?`, options: ["T+1 clear hour", "T+2 working days", "T+3 clear hours", "T+5 clear hours", "End of the business day"], answer: "C" },
                { question: `15. Credit rating agency S&P Global has upgraded India's long-term sovereign credit rating. What is the new rating?`, options: ["BBB-", "A-2", "BBB", "A-3", "Positive"], answer: "C" },
                { question: `16. The Chhattisgarh government is set to launch the "Gaudham Yojana". This new cattle protection scheme will replace which previous scheme?`, options: ["Godhan Nyay Yojana", "Mukhyamantri Gau Seva Yojana", "Gauthan Yojana", "Pashu Dhan Bima Yojana", "Kamdhenu Yojana"], answer: "C" },
                { question: `17. The United States has imposed tariffs on Indian imports. What is the total effective tariff rate on Indian goods from August 27, 2025, and what was the specific reason for the second 25% tariff?`, options: ["25%; for India's trade surplus with the US.", "50%; for India purchasing oil from Russia.", "30%; as a reciprocal tariff measure.", "50%; for India's high tariffs on US goods.", "100%; to push tech firms to invest in the US."], answer: "B" },
                { question: `18. The RBI has granted 'in-principle' approval to AU Small Finance Bank for its transition to a Universal Bank. As per RBI's eligibility criteria, what is the minimum net worth required for such a transition?`, options: ["₹500 crore", "₹750 crore", "₹1,000 crore", "₹1,500 crore", "₹2,000 crore"], answer: "C" },
                { question: `19. The RBI levied a ₹75 lakh monetary penalty on ICICI Bank for non-adherence to regulatory norms. This penalty was imposed under which Act?`, options: ["Reserve Bank of India Act, 1934", "Banking Regulation Act, 1949", "Foreign Exchange Management Act, 1999", "Payment and Settlement Systems Act, 2007", "Negotiable Instruments Act, 1881"], answer: "B" },
                { question: `20. Tamil Nadu has launched the "Thayumanavar Thittam" scheme. What is the primary objective of this scheme?`, options: ["To provide free electricity to farmers.", "To offer financial assistance to women entrepreneurs.", "To deliver ration products at the doorsteps of the elderly and disabled.", "To provide free health check-ups in rural areas.", "To build new houses for the urban poor."], answer: "C" },
                { question: `21. RBI has introduced a new functionality in its "Retail Direct" portal. What does this new feature allow investors to do?`, options: ["Trade in corporate bonds.", "Invest in foreign government securities.", "Mandate automatic placement of bids in primary auctions of Treasury Bills.", "Open a Demat account for equity trading.", "Access real-time stock market data."], answer: "C" },
                { question: `22. Amazon India and the Federation of Indian Export Organizations (FIEO) have signed an MoU to strengthen e-commerce exports for MSMEs. This partnership aligns with Amazon's goal of enabling how much in cumulative e-commerce exports from India by 2030?`, options: ["$20 billion", "$50 billion", "$80 billion", "$100 billion", "$120 billion"], answer: "C" },
                { question: `23. Bharat Earth Movers Limited (BEML) is setting up the "Brahma" Rail Hub in Raisen district, Madhya Pradesh. What is the total investment for this project?`, options: ["₹1,200 crore", "₹1,500 crore", "₹1,800 crore", "₹2,250 crore", "₹5,000 crore"], answer: "C" },
                { question: `24. According to a recent RBI report, Generative AI has the potential to improve banking operations in India by up to what percentage?`, options: ["25%", "35%", "46%", "55%", "62%"], answer: "C" },
                { question: `25. NASSCOM has launched "Makers Honor", a recognition program for engineers and developers. Which company is serving as the outreach partner for this initiative?`, options: ["Microsoft", "Google", "Infosys", "GitHub", "Tata Consultancy Services"], answer: "D" },
                { question: `26. RBI has allowed several regulated entities to provide a partial credit enhancement (PCE) facility. What is the new maximum limit for PCE that a lender can provide, as a percentage of the total bond issue size?`, options: ["20%", "30%", "40%", "50%", "60%"], answer: "D" },
                { question: `27. The "2025 Barclays Private Clients Hurun India Most Valuable Family Businesses" list was released. Which family topped the list for the second consecutive year?`, options: ["The Kumar Mangalam Birla family", "The Jindal family", "The Ambani family", "The Bajaj family", "The Mahindra family"], answer: "C" },
                { question: `28. The Indian Railways conducted a trial run of India's longest freight train, "Rudrastra". What is the length of this train?`, options: ["2.5 km", "3.5 km", "4.0 km", "4.5 km", "5.0 km"], answer: "D" },
                { question: `29. Bank of India (Bol) became the first bank in India to attain the "Standardisation Testing and Quality Certification (STQC)" for its official website. This certification recognizes compliance with which set of guidelines?`, options: ["ISO 9001 and ISO 27001", "GIGW 3.0 and WCAG 2.1", "RBI's Master Circular on Customer Service", "SEBI's LODR Regulations", "CERT-In Cybersecurity Framework"], answer: "B" },
                { question: `30. LTIMindtree, L&T, the Government of Andhra Pradesh, and IBM have partnered to develop India's first Quantum Valley. Where will this valley be established?`, options: ["Hyderabad", "Bengaluru", "Amaravati", "Chennai", "Pune"], answer: "C" },
                { question: `31. The labour bureau has revised the base year for the Consumer Price Index for Agricultural and Rural Labourers (CPI-AL/RL). What is the new base year?`, options: ["2011-12", "2015", "2019", "1999-2000", "2004-05"], answer: "C" },
                { question: `32. S Radha Chauhan has been appointed as the full-time Chairperson of which of the following commissions for a period of 3 years?`, options: ["National Commission for Women", "Union Public Service Commission", "Capacity Building Commission", "Competition Commission of India", "National Human Rights Commission"], answer: "C" },
                { question: `33. Renowned chef Sanjeev Kapoor has been honoured as one of the "Top Agri-Food Pioneers of 2025" by the World Food Prize Foundation. In which category was he recognized?`, options: ["Food Processing & Technology", "Sustainable Agriculture", "Culinary Arts, School Nutrition", "Global Food Security", "Agricultural Innovation"], answer: "C" },
                { question: `34. The Indian Navy simultaneously commissioned two advanced frontline frigates, Udaygiri and Himgiri. Which of these ships is the 100th ship designed by the Navy's Warship Design Bureau?`, options: ["INS Himgiri", "INS Udaygiri", "INS Surat", "INS Nilgiri", "Both equally"], answer: "B" },
                { question: `35. In the inaugural Anderson-Tendulkar Trophy Test series between India and England, who were jointly adjudged as the 'Player of the Series'?`, options: ["Shubman Gill and Ben Stokes", "Mohammed Siraj and Harry Brook", "Shubman Gill and James Anderson", "Shubman Gill and Harry Brook", "Ben Stokes and Sachin Tendulkar"], answer: "D" },
                { question: `36. NITI Aayog's Atal Innovation Mission (AIM) has signed a collaboration with Bhashini. What is the primary aim of this partnership?`, options: ["To develop new AI models for financial markets.", "To provide funding for language-based startups.", "To integrate vernacular AI tools into Atal Incubation Centres.", "To launch a national language translation competition.", "To translate AIM's policies into all official Indian languages."], answer: "C" },
                { question: `37. B2B payments firm PayMate announced its plans to acquire the Indonesian FinTech company DigiAsia. What is the value of this transaction?`, options: ["$100 million", "$200 million", "$300 million", "$400 million", "$500 million"], answer: "D" },
                { question: `38. India will participate as the Guest of Honour at the 38th Bogota International Book Fair (FILBO). In which year will this event take place?`, options: ["2025", "2026", "2027", "2028", "2029"], answer: "B" },
                { question: `39. Moodadi Panchayat in Kozhikode, Kerala, has initiated a "Heat-Resilient Mission" to become the state's first heat-resilient gram panchayat. With which authority has it partnered for this mission?`, options: ["National Disaster Management Authority (NDMA)", "Kerala State Disaster Management Authority (KSDMA)", "Ministry of Environment, Forest and Climate Change", "Indian Meteorological Department (IMD)", "The Energy and Resources Institute (TERI)"], answer: "B" },
                { question: `40. The Rajya Sabha has approved the "Coastal Shipping Bill, 2025", which aims to propel India's coastal cargo traffic to what target by 2030?`, options: ["150 million metric tonnes", "200 million metric tonnes", "230 million metric tonnes", "275 million metric tonnes", "300 million metric tonnes"], answer: "C" },
                { question: `41. Hindustan Zinc Limited has become the first Indian company to join the International Council on Mining and Metals (ICMM). According to the S&P Global Corporate Sustainability Assessment in 2024, how was Hindustan Zinc ranked in its sector?`, options: ["5th most sustainable company", "10th most sustainable company", "3rd most sustainable company", "World's most sustainable company", "2nd most sustainable company in Asia"], answer: "D" },
                { question: `42. ICICI Bank has revised the minimum average monthly balance (MAB) requirement for its savings accounts. What is the new revised MAB for accounts in Metro and Urban cities?`, options: ["₹10,000", "₹15,000", "₹25,000", "₹50,000", "₹7,500"], answer: "B" },
                { question: `43. The first-ever "Khelo India Water Sports Festival (KIWSF)" will be held at Dal Lake, Srinagar. What has been unveiled as the official mascot for this festival?`, options: ["The Snow Leopard", "The Kashmiri Stag (Hangul)", "The Himalayan Monal", "The Himalayan Kingfisher", "The Shikara"], answer: "D" },
                { question: `44. IN-SPACE has selected the PixxelSpace India-led consortium to operate India's first fully indigenous commercial earth observation (EO) satellite constellation. How many satellites will this constellation comprise?`, options: ["8", "10", "12", "15", "20"], answer: "C" },
                { question: `45. The government is planning to slash its ownership in Life Insurance Corporation of India (LIC). What is the extended deadline set by SEBI for LIC to comply with the 10% minimum public shareholding rule?`, options: ["May 2024", "August 2026", "May 16, 2027", "December 2025", "May 16, 2026"], answer: "C" },
                { question: `46. As per the "Numbeo Safety Index mid-2025" rankings, which city has been ranked as the safest city in India?`, options: ["Vadodara", "Ahmedabad", "Pune", "Mangalore", "Navi Mumbai"], answer: "D" },
                { question: `47. The Department for Promotion of Industry and Internal Trade (DPIIT) has signed an MoU with Zepto Private Limited to drive innovation among early-stage startups. What is the name of the initiative launched under this partnership?`, options: ["Zepto Future Forward", "Zepto Leap Accelerator", "Zepto Nova Innovation Challenge", "Zepto Spark Program", "Zepto Ignite"], answer: "C" },
                { question: `48. India has officially nominated a site for inclusion under the 2025-26 UNESCO World Heritage nomination cycle. Which site is it?`, options: ["Bodh Gaya", "Sarnath", "Lumbini", "Kushinagar", "Nalanda"], answer: "B" },
                { question: `49. Kerala State Financial Enterprises (KSFE) has become the first miscellaneous non-banking financial company (NBFC) in India to achieve what business turnover milestone?`, options: ["₹50,000 crore", "₹75,000 crore", "₹1 lakh crore", "₹1.25 lakh crore", "₹1.5 lakh crore"], answer: "C" },
                { question: `50. According to the GDP predictions table provided in the document, what is the Reserve Bank of India's (RBI) forecast for India's GDP growth in FY26?`, options: ["6.6%", "6.4%", "6.5%", "6.3%", "6.2%"], answer: "C" }
            ];

            const quizForm = document.getElementById('quizForm');
            const resultsContainer = document.getElementById('results');
            const submitButton = document.getElementById('submitButton');
            const startButton = document.getElementById('startButton');
            const startContainer = document.getElementById('start-container');
            const quizContainer = document.getElementById('quiz-container');
            const timerElement = document.getElementById('timer');
            
            let timerInterval;

            const loadQuiz = () => {
                let quizHTML = '';
                quizData.forEach((item, index) => {
                    quizHTML += `<div class="question-block" id="q${index + 1}"><p>${item.question}</p><div class="options">`;
                    const optionLetters = ['A', 'B', 'C', 'D', 'E'];
                    item.options.forEach((option, i) => {
                        quizHTML += `<div><input type="radio" name="q${index + 1}" id="q${index + 1}${optionLetters[i]}" value="${optionLetters[i]}"><label for="q${index + 1}${optionLetters[i]}">${optionLetters[i]}) ${option}</label></div>`;
                    });
                    quizHTML += `</div></div>`;
                });
                quizForm.innerHTML = quizHTML;
            };

            const startQuiz = () => {
                startContainer.style.display = 'none';
                quizContainer.style.display = 'block';
                timerElement.style.display = 'block';
                let timeLimit = 20 * 60;

                timerInterval = setInterval(() => {
                    if (timeLimit < 0) {
                        clearInterval(timerInterval);
                        alert("Time's up! The quiz will now be submitted.");
                        showResults();
                        return;
                    }
                    const minutes = Math.floor(timeLimit / 60);
                    const seconds = timeLimit % 60;
                    timerElement.textContent = `${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`;
                    timeLimit--;
                }, 1000);
            };

            const showResults = () => {
                clearInterval(timerInterval);
                timerElement.style.display = 'none';

                let score = 0, correctCount = 0, incorrectCount = 0, attemptedCount = 0;

                quizData.forEach((item, index) => {
                    const questionBlock = document.getElementById(`q${index + 1}`);
                    const selectedOption = questionBlock.querySelector(`input[name="q${index + 1}"]:checked`);
                    
                    questionBlock.querySelectorAll('input[type="radio"]').forEach(radio => radio.disabled = true);

                    if (selectedOption) {
                        attemptedCount++;
                        const userAnswer = selectedOption.value;
                        const userLabel = questionBlock.querySelector(`label[for="${selectedOption.id}"]`);
                        const correctLabel = questionBlock.querySelector(`label[for="q${index + 1}${item.answer}"]`);
                        
                        if (userAnswer === item.answer) {
                            score++;
                            correctCount++;
                            userLabel.classList.add('correct-answer');
                        } else {
                            score -= 0.25;
                            incorrectCount++;
                            userLabel.classList.add('user-incorrect-choice');
                            correctLabel.classList.add('correct-answer');
                        }
                    }
                });

                resultsContainer.innerHTML = `<h2>Quiz Results</h2>
                    <p><strong>Final Score:</strong> ${score.toFixed(2)}</p>
                    <p><strong>Correct Answers:</strong> ${correctCount}</p>
                    <p><strong>Incorrect Answers:</strong> ${incorrectCount}</p>
                    <p><strong>Attempted:</strong> ${attemptedCount} / 50</p>`;
                
                submitButton.disabled = true;
                submitButton.style.display = 'none';
                resultsContainer.scrollIntoView({ behavior: 'smooth' });
            };

            loadQuiz();
            startButton.addEventListener('click', startQuiz);
            submitButton.addEventListener('click', showResults);
        });
    </script>
</body>
</html>
