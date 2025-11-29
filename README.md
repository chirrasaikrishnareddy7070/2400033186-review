x# 2400033186-review
# make_review.py
 # Requires: pip install reportlab
 from reportlab.lib.pagesizes import A4
 from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
 from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer
 from reportlab.lib.units import inch
 import textwrap
 import os
 student_name = "Chirra Sai Krishna Reddy"
 roll_no = "2400033186"
 college = "Your College / Department Here"
 output_filename = "Improving_Interaction_Review.pdf"
 output_path = os.path.join(os.getcwd(), output_filename)
 title = "REVIEW: Improving Interaction Between Citizens and Politicians"
 review_paragraphs = [
    "The interaction between citizens and politicians forms the backbone...",
    "One of the major challenges in citizen–politician interaction is...",
    "The advancement of digital technologies has provided new...",
    "However, digital communication alone cannot solve all problems...",
    "Educational initiatives, civic awareness programs...",
    "Conclusion: Improving interaction between citizens and politicians..."
 ]
 def build_pdf(path):
    doc = SimpleDocTemplate(path, pagesize=A4,
                            rightMargin=72, leftMargin=72,
                            topMargin=72, bottomMargin=72)
    styles = getSampleStyleSheet()
    title_style = styles['Title']
    normal_style = styles['BodyText']
    custom_para_style = ParagraphStyle('Custom', parent=normal_style, leading=14)
    story = []
    story.append(Paragraph(title, title_style))
    story.append(Spacer(1, 0.15 * inch))
    story.append(Paragraph(f"Student Name: {student_name}", normal_style))
    story.append(Paragraph(f"Roll No.: {roll_no}", normal_style))
    story.append(Paragraph(f"College/Department: {college}", normal_style))
    story.append(Spacer(1, 0.2 * inch))
    for para in review_paragraphs:
        story.append(Paragraph(para, custom_para_style))
        story.append(Spacer(1, 0.12 * inch))
    doc.build(story)
 if __name__ == "__main__":
    build_pdf(output_path)
    print("PDF created successfully:", output_path)
