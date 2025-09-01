# Eradicate-Hunger
# 🌍 Learn4All – Ending Hunger with Technology (SDG 2: Zero Hunger)

A comprehensive web platform designed to promote inclusive access to knowledge and tools that support **SDG 2: Zero Hunger**.  
The project combines real-time data, interactive learning, and community-driven features to empower both the **general public** and **farmers**, making complex
information about hunger and sustainable agriculture **accessible, practical, and engaging**.

---

## 🚀 Live Demo
🔗 [View the deployed project here](https://cc133dd3.heyboss.tech/0722568a/)

---

## 🎯 Target Audience
- **General Public** → Raise awareness on hunger and food security issues  
- **Farmers** → Access practical tools, sustainable farming techniques, and educational resources  

---

## ✨ Key Features
- **Interactive World Map** → Real-time hunger statistics, food insecurity hotspots, and success stories of sustainable farming.  
- **Hunger & Agriculture Dashboards** → Dynamic charts and graphs with data from FAO, WFP, and UN Data APIs.  
- **Sustainable Farming Explorer** → Modules on permaculture, agroforestry, aquaponics, plus tutorials and farmer testimonials.  
- **User Stories & Testimonials** → Inspiring content (videos, podcasts, blogs) from smallholder farmers and food relief workers.  
- **Take Action Hub** → Donation, volunteer sign-up, petitions, and local initiatives.  
- **Gamified Learning Quizzes** → Interactive quizzes about food systems, hunger myths, and sustainable diets.  
- **Food Waste Tracker** → Log and measure your food waste with reduction tips.  
- **Educational Modules** → Downloadable lessons categorized by age groups.  
- **Community Forum** → Discussion board for collaboration and knowledge sharing.  
- **Sustainable Marketplace** → Connects local farmers, co-ops, and ethical food brands.  

---

## 🌟 Advanced Features
- **Augmented Reality Garden** → Learn home gardening through AR.  
- **Virtual Farm Tours** → Explore sustainable farms in 360° video.  
- **Carbon Footprint Calculator** → Evaluate dietary environmental impacts.  

---

## 🎨 Recent Improvements
- Swappable **video backgrounds** for a more dynamic and appealing UI.  
- New **FAQ section** with common questions.  
- “Comprehensive Tools for Change” now includes **View the Map**, **See the Data**, and **Learn to Farm**.  
- Added **real user stories** (not placeholders).  
- Integrated a **short explainer video** about the mission and impact.  
- Fixed button hover issues so text remains visible.  
- Made all buttons fully functional (donation, volunteer sign-up, quiz, waste tracker, educational resources).  
- Added **admin dashboard** for managing data (volunteers, donations, quizzes, materials, stories).  

---

## 🛠️ Tech Stack
**Frontend**  
- React + Tailwind CSS  
- Responsive design with WCAG accessibility standards  

**Backend**  
- Supabase (authentication, database, API endpoints)  
- Node.js / Express (for future expansions)  

**Database**  
- Tables for volunteers, donations, quiz submissions, waste tracker, educational materials, and stories  

**Data Visualization**  
- Chart.js / Recharts for dashboards and interactive statistics  

---

## 📂 Project Structure
src/
├── components/ # UI components (buttons, forms, modals, layout)
├── pages/ # Main pages (Home, Quiz, Waste Tracker, Educational Materials, Stories, Admin)
├── hooks/ # Custom hooks (user authentication, data fetching)
├── supabase/ # Configurations & migrations for database
└── app.jsx # App routes and global setup

yaml
Copy code

---

## ⚙️ Setup & Deployment
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/learn4all-sdg2.git
   cd learn4all-sdg2
Install dependencies:

bash
Copy code
npm install
Configure Supabase:

Add your Supabase credentials to .env

Run migrations from supabase/migrations/

Start the development server:

bash
Copy code
npm run dev
Deploy to Bolt, Vercel, or Netlify.

📊 Roadmap
 Expand educational modules by age group

 Add more farmer testimonials and podcasts

 Release AR gardening module for mobile

 Launch virtual farm tours

🤝 Contributing
Contributions are welcome!

Fork this repo

Create a feature branch (git checkout -b feature-name)

Commit your changes (git commit -m "Add feature X")

Push to your branch and open a PR

📜 License
This project is licensed under the MIT License.

🙌 Acknowledgements
FAO – Food and Agriculture Organization

WFP – World Food Programme

UN Data – Global statistics

🌱 Together, we can leverage technology to fight hunger and build sustainable food systems for all.
