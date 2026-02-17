# Upload Guide - FPL Analytics Project

## Complete Step-by-Step Instructions

### Step 1: Create Project Folder

```bash
# Open Terminal
cd ~/Downloads
mkdir FPLAnalytics
cd FPLAnalytics

# Verify location
pwd
# Should show: /Users/abu/Downloads/FPLAnalytics
```

### Step 2: Add All Files

**Download from chat and add to FPLAnalytics folder:**
1. fpl_analytics_refactored.ipynb (download from chat)
2. README.md (download from chat)
3. requirements.txt (download from chat)
4. .gitignore (download from chat)

**Create FPL1 subfolder with your data:**
```bash
mkdir FPL1
# Copy your GameWeek Excel files into FPL1/
cp ~/Downloads/gw_6.xlsx FPL1/
cp ~/Downloads/gw_7.xlsx FPL1/
cp ~/Downloads/gw_8.xlsx FPL1/
cp ~/Downloads/gw_9.xlsx FPL1/
```

### Step 3: Verify Structure

```bash
ls -la

# Should see:
# - fpl_analytics_refactored.ipynb
# - README.md
# - requirements.txt
# - .gitignore
# - FPL1/ (folder)

ls FPL1/
# Should see your Excel files
```

### Step 4: Run the Notebook

**IMPORTANT: Run to get results!**

```bash
jupyter notebook fpl_analytics_refactored.ipynb
```

**Capture:**
- Best model name
- R², RMSE, MAE, MAPE
- Optimal K for clustering
- Top features

### Step 5: Update README

Fill in performance results with your actual numbers.

### Step 6: Git Upload

```bash
git init
git add .
git status
# Verify Excel files are NOT listed (ignored)

git commit -m "Initial commit: FPL analytics with temporal validation (R²: X.XX, RMSE: X.XX)"

# Create repo on github.com first, then:
git remote add origin https://github.com/Abu-249607/fpl-analytics.git
git branch -M main
git push -u origin main
```

### Step 7: Pin Repository

Pin all 5 projects on GitHub profile!

---

## Your 5-Project Portfolio

1. **Stock Prediction** (Finance, 79% R²)
2. **Churn Prediction** (Business, 61% F1)
3. **Spam Detection** (Security, 68% F1)
4. **Movie Recommendation** (Entertainment, 70% F1)
5. **FPL Analytics** (Sports, [Your R²])

**Complete, diverse, production-ready ML portfolio!** 🚀
