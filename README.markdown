# SleepInc SleepScope Data Analysis

## Project Overview
This project analyzes anonymized sleep and lifestyle data from SleepInc's SleepScope app to uncover relationships between exercise, gender, occupation, and sleep quality. The dataset, `sleep_health_data.csv`, contains 374 records with 13 columns detailing sleep metrics, physical activity, stress levels, and demographic information. The analysis is performed using Python in a Jupyter notebook (`notebook.ipynb`).

## Dataset Description
The dataset (`sleep_health_data.csv`) includes average values over six months for each individual, with the following columns:

| Column | Description |
|--------|-------------|
| Person ID | Unique identifier for each individual |
| Gender | Male or Female |
| Age | Age in years |
| Occupation | Person's profession |
| Sleep Duration (hours) | Average daily sleep hours |
| Quality of Sleep (scale: 1-10) | Subjective sleep quality rating |
| Physical Activity Level (minutes/day) | Average daily physical activity |
| Stress Level (scale: 1-10) | Subjective stress level rating |
| BMI Category | Underweight, Normal, Overweight, or Obese |
| Blood Pressure (systolic/diastolic) | Average blood pressure |
| Heart Rate (bpm) | Average resting heart rate |
| Daily Steps | Average daily steps |
| Sleep Disorder | None, Insomnia, or Sleep Apnea |

## Prerequisites
To run this project, you need the following:
- Python 3.11 or higher
- Jupyter Notebook or JupyterLab
- Required Python packages:
  - `pandas`

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/.git
   cd 
   ```
2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. Install required packages:
   ```bash
   pip install pandas jupyter
   ```
4. Ensure the dataset (`sleep_health_data.csv`) is in the project directory.

## Usage
1. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
2. Open `notebook.ipynb` in the Jupyter interface.
3. Run the cells sequentially to perform the analysis. The notebook includes:
   - Loading and previewing the dataset
   - Identifying the occupation with the lowest sleep duration
   - Identifying the occupation with the lowest sleep quality
   - Calculating the ratio of users with Insomnia in each BMI category

## Project Structure
- `notebook.ipynb`: Jupyter notebook containing the data analysis code
- `sleep_health_data.csv`: Dataset with sleep and lifestyle metrics
- `settings.json`: Configuration file for git settings
- `README.md`: This file

## Results
The analysis yields the following insights:
- **Lowest Sleep Duration**: Sales Representatives have the lowest average sleep duration.
- **Lowest Sleep Quality**: Sales Representatives also report the lowest average sleep quality, indicating a consistent pattern.
- **Insomnia Ratios by BMI Category**:
  - Normal: 56% of users have Insomnia
  - Overweight: 50% of users have Insomnia
  - Obese: 40% of users have Insomnia

## Contributing
Contributions are welcome! Please fork the repository, create a new branch, and submit a pull request with your changes.