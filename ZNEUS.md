





![](Aspose.Words.4c17c5a8-1a24-4876-85aa-486fcecce1b9.001.jpeg)


# **Slovenská technická univerzita v Bratislave Fakulta informatiky a informačných technológií**
**               

`                  `**Ilkovičova 2, 842 16 Bratislava 4**




`   `Predmet / Subject

# **ZNEUS/  Základy neurónových sietí**


<a name="_2o7q62ndufbe"></a>**Zadanie  - MLP**

**Credit Risk Assessment - Multi-Layer Perceptron Model**




Ak. Rok / Academic term: 2025/2026, zimny semester





**Študent / Students**  Bei Veronika, 









## **Project Overview**
This project implements a Multi-Layer Perceptron (MLP) neural network for credit risk assessment using the German Credit Dataset. The goal is to classify customers as "good" or "bad" credit risks based on various financial and personal attributes.
## **Dataset Description**
- **Source**: German Credit Dataset (dataset\_31\_credit-g.csv)
- **Size**: 1,000 samples with 21 features
- **Target Variable**: Binary classification ("good" vs "bad" credit)
- **Class Distribution**: 70% good credit, 30% bad credit

## **1. Data Analysis**
### **Initial Exploration**
The dataset contains both numerical and categorical features:

**Numerical Features (7):**

- duration: Credit duration in months (mean: 20.9, range: 4-72)
- credit\_amount: Credit amount (mean: 3,271, range: 250-18,424)
- installment\_commitment: Installment rate (1-4)
- residence\_since: Years at current residence (1-4)
- age: Age in years (mean: 35.5, range: 19-75)
- existing\_credits: Number of existing credits (1-4)
- num\_dependents: Number of dependents (1-2)

**Categorical Features (14):**

- checking\_status: Checking account status (4 unique values)
- credit\_history: Credit history (5 unique values)
- purpose: Purpose of credit (10 unique values)
- savings\_status: Savings account status (5 unique values)
- employment: Employment duration (5 unique values)
- personal\_status: Personal status and gender (4 unique values)
- property\_magnitude: Property ownership (4 unique values)
- housing: Housing type (3 unique values)
- job: Job category (4 unique values)
- foreign\_worker: Foreign worker status (2 unique values)
### **Data Quality Assessment**
**Missing Values**: After replacing 'none' strings with NaN: 

- other\_parties: 90.7% missing
- own\_telephone: 59.6% missing
- other\_payment\_plans: 81.4% missing

**Action Taken**: Removed columns with >50% missing values

`      `**Duplicates**: None found

`     `**Final Features**: 18 (after dropping 3 columns with excessive missing values)


## **2. Data Preprocessing and Normalization**
1. **Feature-Target Separation** 
   1. Target: class column (converted to 0/1: 0=bad, 1=good)
   1. Features: All remaining 17 columns
1. **Categorical Encoding** 
   1. Applied LabelEncoder to all categorical features
   1. Converts string categories to numerical values
1. **Feature Scaling** 
   1. Applied StandardScaler for normalization
   1. Transforms features to have mean=0 and std=1
   1. Ensures all features contribute equally to model training
1. **Conversion to PyTorch Tensors** 
   1. Features: torch.float32
   1. Labels: torch.long
## **3. Data Split**
### **Split Strategy:**
**Training Set**: 70% (700 samples)

**Validation Set**: 15% (150 samples)

**Test Set**: 15% (150 samples)
###
### **Implementation Details:**
- Used train\_test\_split with stratify=y to maintain class distribution
- Random state = 42 for reproducibility
- Two-stage split: 
  - 70% train, 30% temporary (validation + test)
  - 50-50 split of temporary set into validation and test
### **Configurable Hyperparameters:**
1. hidden\_dim: Number of neurons in hidden layers (32, 64, 128)
1. dropout: Dropout rate (0, 0.1, 0.25)
1. num\_hidden\_layers: Number of hidden layers (1, 2)
1. learning\_rate: Learning rate (0.0001, 0.001)
1. batch\_size: Batch size (32, 64)
1. weight\_decay: L2 regularization (0, 0.0001, 0.001)
1. optimizer: Optimizer type ("adam", "sgd")
1. epochs: Training epochs (50)
1. ## **Experiment Tracking**


### **Weights & Biases (wandb) Integration:**
- **Tracked Metrics**: 
  - Training loss and accuracy
  - Validation loss and accuracy
  - Test loss and accuracy
  - Learning rate
  - Best validation accuracy
  - Best epoch number
### **Model Checkpointing:**
- Saves best model based on validation accuracy
- Stores as best\_model.pth
- Uploads as wandb artifact for version control


## **6. Experiments and Improvement Techniques**
### **Training Process:**
1. **Forward Pass**: 

`     `Compute predictions 

`     `Calculate cross-entropy loss

1. **Backward Pass**: 

`     `Compute gradients

`     `Update weights using optimizer

1. **Validation**: 

`      `Evaluate on validation set after each epoch

`      `Save model if validation accuracy improves

1. **Final Testing**: 

`      `Load best model checkpoint

`      `Evaluate on held-out test set
### **Improvement Techniques Implemented:**
1. **Dropout Regularization** 
   1. Prevents overfitting
   1. Randomly drops neurons during training
   1. Rates tested: 0%, 10%, 25%
1. **Weight Decay (L2 Regularization)** 
   1. Penalizes large weights
   1. Values tested: 0, 0.0001, 0.001
1. **Skip Connections** 
   1. Enables better gradient flow
   1. Helps with deeper networks
   1. Optional feature toggle
1. **Bottleneck Layers** 
   1. Reduces dimensionality
   1. Forces model to learn compressed representations
   1. Creates hidden\_dim  -> hidden\_dim//2 -> hidden\_dim flow
1. **Batch Normalization** (implicit through StandardScaler) 
   1. Normalizes input features
   1. Stabilizes training
1. **Early Stopping** (implicit) 
   1. Saves best model based on validation accuracy
   1. Prevents overfitting from excessive training

2
