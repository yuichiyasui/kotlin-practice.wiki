## 実践内容
- Kotlin で Springboot を使った REST API のサンプルを作成する

## API概要
- 連絡先管理ツールの REST API
- 連絡先の登録, 参照, 編集, 削除ができる
- O/R Mapper は mybatis を使用する
- DB は PostgreSQL を使用する
- DB はローカル環境に直接インストールせず Docker コンテナ上にインストールする
- API　のインターフェースは Open API で確認できるようにする
- 単体テストを CI 上で実行する

### DB定義

**addresses**
| column_name | type | rules |
| ----------- | ---- | ----- |
| ID | SERIAL |  |
| first_name | VARCHAR(10) | NOT NULL |
| last_name | VARCHAR(10) | NOT NULL |
| first_name_kana | VARCHAR(10) | |
| last_name_kana | VARCHAR(10) | |
| birthday | DATE | |
| gender_id | INTEGER | |
| email | VARCHAR(255) | NOT NULL |
| prefecture_id | INTEGER | |
| city | VARCHAR(255) | |
| block | VARCHAR(255) | |
| building | VARCHAR(255) | |
| phone_number | VARCHAR(15) | |
| created_at | TIMESTAMP | NOT NULL |
| updated_at | TIMESTAMP | NOT NULL |
| deleted_at | TIMESTAMP | |
| deleted | BOOLEAN | NOT NULL |

**prefectures**
| column_name | type | rules |
| ----------- | ---- | ----- |
| id | INTEGER | UNIQUE |
| name | varchar(5) | NOT NULL |
| name_kana | varchar(10) | NOT NULL |
