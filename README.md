<h1 align="center">🎬 Fine-Tuning BERT on IMDb Dataset</h1>

<p align="center">
  <strong>A complete guide to fine-tuning BERT for Sentiment Analysis</strong><br>
  Train and evaluate <code>bert-base-uncased</code> on the IMDb dataset using HuggingFace Transformers.
</p>

<hr>

<h2>📌 Project Overview</h2>

<p>
This project demonstrates how to fine-tune <strong>BERT</strong> with the <strong>IMDb dataset</strong> for binary sentiment classification (Positive/Negative).  
It uses HuggingFace <code>transformers</code>, <code>datasets</code>, and <code>Trainer</code> API for an end-to-end workflow.
</p>

<ul>
  <li>🎥 <strong>IMDb Dataset</strong>: 50,000 labeled movie reviews</li>
  <li>🤗 <strong>HuggingFace Trainer API</strong>: Simplified training & evaluation</li>
  <li>📊 <strong>Evaluation Metrics</strong>: Accuracy, Loss</li>
  <li>💾 <strong>Save & Reload</strong>: Store fine-tuned model and tokenizer</li>
</ul>

<hr>

<h2>🚀 Features</h2>

<ul>
  <li>✅ Load & preprocess dataset using <code>datasets</code></li>
  <li>⚡ Tokenize text with <code>AutoTokenizer</code></li>
  <li>🤖 Fine-tune <code>bert-base-uncased</code> for classification</li>
  <li>📈 Evaluate performance with HuggingFace <code>Trainer</code></li>
  <li>💡 Export trained model for reuse</li>
</ul>

<hr>

<h2>🧠 How It Works</h2>

<ol>
  <li>Install dependencies (<code>transformers</code>, <code>datasets</code>, <code>torch</code>)</li>
  <li>Load IMDb dataset with <code>load_dataset("imdb")</code></li>
  <li>Tokenize reviews with <code>bert-base-uncased</code> tokenizer</li>
  <li>Fine-tune BERT using HuggingFace <code>Trainer</code></li>
  <li>Evaluate & save the fine-tuned model</li>
</ol>

<hr>

<h2>📂 Folder Structure</h2>

<pre>
fine-tuning-bert-imdb/
├── finetuning.ipynb          ← Training script
├── requirements.txt          ← Dependencies
├── README.md                 ← Documentation
└── results/                  ← Saved fine-tuned model & tokenizer
</pre>

<hr>

<h2>⚙️ Setup Instructions</h2>

<ol>
  <li>Clone the repository</li>
  <pre><code>git clone https://github.com/yourusername/fine-tuning-bert-imdb</code></pre>

  <li>Install dependencies</li>
  <pre><code>pip install -r requirements.txt</code></pre>

  <li>Run the training script</li>
  <pre><code>python train.py</code></pre>
</ol>

<hr>

<h2>🧪 Sample Outputs</h2>

- **Training Progress**  
  Epoch 1/1 → Train Loss: 0.32 | Eval Loss: 0.29 | Accuracy: 0.91 🎯  

- **Evaluation Results**  
  <code>{'eval_loss': 0.29, 'eval_accuracy': 0.91}</code> ✅  

- **Prediction Example**  
  <code>"The movie was absolutely fantastic!"</code> → Positive 😍  
  <code>"I hated the plot and the acting."</code> → Negative 😡  

<hr>

<h2>🙌 Credits</h2>

<p>
Created by <strong>Mehadi Hassan</strong> as part of HuggingFace NLP learning projects.  
Special thanks to 🤗 HuggingFace for the amazing ecosystem.
</p>

<hr>

<p align="center">⭐ Star this repo if you find it helpful for your NLP journey!</p>
