# 🍴 Fork

A fork is your own copy of the Rexo Code repository on GitHub. It lets you make changes without modifying the main repository directly.

## 🚀 Create a Fork

Open the [Rexo Code repository](https://github.com/Daksh-Saboo/Rexo-Code) and select **Fork**.

After creating your fork, clone it locally:

```bash
git clone https://github.com/<your-username>/Rexo-Code.git
cd Rexo-Code
```

## 🔧 Make Changes

Create a branch for your work:

```bash
git switch -c feature/my-change
```

Make and test your changes, then commit them:

```bash
git add .
git commit -m "Add my change"
git push -u origin feature/my-change
```

## 🔀 Pull Request

After pushing your branch, open a **Pull Request** from your fork to the Rexo Code repository.

See [Contributing](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Contributing) for the contribution workflow.