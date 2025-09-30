# UI
- themeをclassのstatic変数で定義することで一括で管理可能
- 使いまわせるウィジェットは積極的に使い回す
- 機能(入力フォーム、ボタンなど)とデザインを別々で管理
- デザインクラスへの記述はあくまでボタンやフィールドの大きさだけ。レイアウトはpaddingやalignなどを用いて行う。
- TextFieldは内部でmain.dartのthemeに設定したinputDecorationThemeを参照する

# 設計
- `model`: データの保持, `repository`: データに対する操作

# 汎用
- 共通部分とそうでない部分がどこなのか意識しながらモデリングする

# Python
- `Python -m venv venv`で環境作成？
- `source ./venv/bin/activate`を実行し仮想環境を有効化？

# API
- ブラウザのURLはGET専用
- POSTする際のRiquest.bodyにJSON形式のデータを格納できる
- @アノテーションによって指定されたエンドポイントメソッドの引数はリクエストのデータを格納できる形式である必要がある
- FastAPIはリクエストに格納されたデータのパース→バリデーション→インスタンス化を自動で行う
- `Base.metadata.create_all(engine)`でBaseを継承しているデータを全て登録する
```python
Base = declarative_base()
class User(Base):
    __tablename__ = 'users'
    
    id = Column(TEXT, primary_key=True)
    name = Column(VARCHAR(100))
    email = Column(VARCHAR(100))
    password = Column(LargeBinary)
```
- Baseを継承したクラスがテーブルを表す？

### 要勉強
- themeの使い方
> - scaffoldBackgroundColorとか
- RichText