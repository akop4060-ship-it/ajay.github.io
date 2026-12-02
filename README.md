import pypandoc

readme = """# Ajay

**BCA Student | Aspiring Data Analyst**

Delhi, India  
📞 7042850995  
✉️ [akop4060@gmail.com](mailto:akop4060@gmail.com)

## About Me

I am a motivated Bachelor of Computer Applications (BCA) student with an interest in data analytics and business intelligence. I am familiar with Microsoft Excel and Power BI and have beginner-level knowledge of data analysis.

I am seeking an internship or entry-level opportunity to gain practical experience, strengthen my analytical skills, and contribute to data-focused work.

## Education

**Bachelor of Computer Applications (BCA)**  
IITM Janakpuri  
First year completed · Expected graduation: 2028

- Class 12: 65%
- Class 10: 50%

## Technical Skills

- Microsoft Excel
- Power BI
- Basic computer skills
- Data analysis (beginner)

## Languages

- English
- Hindi

## Interests

- Learning new technology
- Video games

---

*This README reflects the information provided in my resume. No unverified work experience, certifications, or project claims have been added.*
"""

output_path = "/mnt/data/README.md"
pypandoc.convert_text(
    readme,
    "md",
    format="md",
    outputfile=output_path,
    extra_args=["--standalone"]
)
print(f"Created {output_path}")
