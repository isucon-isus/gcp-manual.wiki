1. [Google Cloud SDKのサイト](https://cloud.google.com/sdk/#nix)へアクセスし，Cloud SDKをダウンロードし，インストールします．
2. Cloud SDKにより，`~/.bashrc`に以下のような設定が追加されます．必要に応じて，`~/.profile`などに移動してください．
   ```
   # The next line updates PATH for the Google Cloud SDK.
   source '/Users/umireon/google-cloud-sdk/path.bash.inc'

   # The next line enables shell command completion for gcloud.
   source '/Users/umireon/google-cloud-sdk/completion.bash.inc'
   ```
3. `gcloud auth login`コマンドを実行し，Google Compute Platformへログインします．
   ログインは，ブラウザを用いて行われます．
   ```
   $ gcloud auth login
   Saved Application Default Credentials.

   You are now logged in as [umireon@example.com].

   Your current project is [some-project].  You can change this setting by running:
   $ gcloud config set project PROJECT_ID

   Updates are available for some Cloud SDK components.  To install
   them, please run:
   $ gcloud components update
   ```
   ![ログイン画面](https://github.com/isucon-isus/gcp-manual/wiki/images/gcloud-auth-login.png)
4. `gcloud config set project`コマンドにより，適当なプロジェクトを選択します．
   プロジェクト名は，[Google Developers Console](https://console.developers.google.com)の上部で確認できます．
   ![プロジェクト名の位置](https://github.com/isucon-isus/gcp-manual/wiki/images/gcloud-config-set-project.png)
5. おめでとうございます．`gcloud`コマンドが使えるようになりました！