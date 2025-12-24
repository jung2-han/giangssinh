# Huong Dan Upload Len GitHub

## Buoc 1: Tao Repository Tren GitHub

1. Dang nhap vao GitHub (https://github.com)
2. Click vao dau `+` o goc phai tren cung
3. Chon "New repository"
4. Dat ten repository (vi du: `christmas-gift`)
5. Chon "Public" de moi nguoi co the xem
6. Khong can chon "Initialize with README" (vi ta da co)
7. Click "Create repository"

## Buoc 2: Push Code Len GitHub

### Neu ban chua co Git:

Windows:
- Download tu: https://git-scm.com/download/win
- Cai dat va khoi dong lai may

Mac/Linux:
```bash
# Mac (voi Homebrew)
brew install git

# Linux (Ubuntu/Debian)
sudo apt-get install git
```

### Cac Lenh Git:

```bash
# 1. Mo Terminal/CMD tai thu muc project
cd /path/to/2010

# 2. Khoi tao Git repository
git init

# 3. Them tat ca file
git add .

# 4. Tao commit dau tien
git commit -m "Initial commit: Christmas gift website"

# 5. Thay ten branch thanh main (neu can)
git branch -M main

# 6. Them remote URL (thay YOUR_USERNAME va REPO_NAME)
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

# 7. Push code len GitHub (thay YOUR_GITHUB_TOKEN)
git push -u origin main
```

Luu y:
- Thay `YOUR_USERNAME` bang ten GitHub cua ban
- Thay `REPO_NAME` bang ten repository ban vua tao
- Khi duoc hoi mat khau, su dung Personal Access Token (khong phai mat khau GitHub)

## Buoc 3: Tao Personal Access Token

1. Vao https://github.com/settings/tokens
2. Click "Generate new token"
3. Dat ten (vi du: "Christmas Gift Website")
4. Chon scopes: `repo`
5. Click "Generate token"
6. Copy token nay va luu an toan (chi hien thi 1 lan!)
7. Dung token nay lam mat khau khi push

## Buoc 4: Deploy Len GitHub Pages (Tuy Chon)

Neu ban muon trang web co the truy cap truc tiep qua URL:

1. Vao Repository -> Settings -> Pages
2. Chon Source: "Deploy from a branch"
3. Chon Branch: `main`
4. Chon Folder: `/ (root)`
5. Click "Save"
6. Doi vai phut de deploy
7. Truy cap URL: `https://YOUR_USERNAME.github.io/REPO_NAME/christmas.html`

## Buoc 5: Cap Nhat Code (Lan Sau)

Khi ban thay doi code:

```bash
# 1. Mo Terminal tai thu muc project
cd /path/to/2010

# 2. Them file da thay doi
git add .

# 3. Tao commit moi
git commit -m "Update: Mo ta cac thay doi"

# 4. Push len GitHub
git push
```

## Troubleshooting

### Loi: "fatal: not a git repository"
```bash
git init
```

### Loi: "Authentication failed"
- Kiem tra lai username/password (token)
- Hoac tao Personal Access Token moi

### Loi: "Permission denied"
- Kiem tra quyen truy cap repository
- Hoac them SSH key

## Huu Ich

- GitHub Docs: https://docs.github.com
- Git Cheat Sheet: https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf
- GitHub Pages: https://pages.github.com/

---

Chuc ban thanh cong!
