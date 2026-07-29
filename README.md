# SM-AI-
# ZIP extract karo aur folder mein jaao
cd ~/Downloads
unzip sm-ai-source.zip
cd sm-ai-build

# GitHub pe push karo
git init
git add .
git commit -m "SM AI by Shreyansh Mewara"
git branch -M main
git remote add origin https://github.com/dilipmewaradilip-wq/SM-AI.git
git push -u origin main
