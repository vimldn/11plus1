# 11+ Exam Question Generator

A comprehensive, free practice question generator for 11+ entrance exams with exam board-specific questions.

## 🎯 Features

### **3-Step User Journey**
1. **Choose Exam Board** - Large buttons for GL Assessment, CEM, or ISEB
2. **Select Subject** - Maths, English, Verbal Reasoning, or Non-Verbal Reasoning
3. **Practice Questions** - Authentic exam-style questions with detailed explanations

### **Exam Board Specific Questions**
- ✅ **GL Assessment** - Most common grammar school format
- ✅ **CEM (Durham)** - Alternative grammar school format  
- ✅ **ISEB Pre-Test** - Independent school entrance

### **Question Features**
- Authentic exam-style questions based on real past papers
- Detailed step-by-step explanations
- Exam-specific tips and strategies
- Question type labels (e.g., "GL Maths - Number Sequences")
- Multiple choice format matching real exams

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Open http://localhost:3000
```

## 📦 Build for Production

```bash
npm run build
npm start
```

## 🎨 Tech Stack

- **Next.js 14** with App Router
- **TypeScript** for type safety
- **Tailwind CSS** for styling
- **React 18** with hooks

## 📚 Question Bank Structure

Questions are organized by:
```
questionBankByExam
├── GL
│   ├── maths
│   ├── english
│   ├── verbal
│   └── non-verbal
├── CEM
│   ├── maths
│   ├── english
│   ├── verbal
│   └── non-verbal
└── ISEB
    ├── maths
    ├── english
    ├── verbal
    └── non-verbal
```

## ✏️ Adding More Questions

Edit `app/page.tsx` and add questions to the `questionBankByExam` object:

```typescript
{
  type: "GL Maths - Your Topic",
  question: "Your question here",
  options: ["Option A", "Option B", "Option C", "Option D", "Option E"],
  answer: "Correct answer",
  explanation: "Why this is correct",
  examTip: "Strategy for this question type"
}
```

## 🎓 Exam Board Information

### GL Assessment
- Used by: Kent, Buckinghamshire, Birmingham, Gloucestershire
- Format: Paper-based, multiple choice
- Separate timed sections per subject

### CEM (Centre for Evaluation & Monitoring)
- Used by: Some grammar schools and independents
- Format: Mixed question papers
- Combines multiple subjects in one paper

### ISEB Pre-Test
- Used by: Top independent schools
- Format: Computer-based adaptive test
- Questions adjust based on performance

## 📱 Deployment

Deploy to Vercel:
```bash
vercel
```

Or any Next.js compatible platform.

## 📄 License

MIT License - Free for educational use

## 🤝 Contributing

Add more questions, fix typos, or improve explanations by editing `app/page.tsx`!

---

**Made with ❤️ for students preparing for 11+ exams**
