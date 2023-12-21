# As SVG

![Documents/DBDiogram.svg](https://github.com/SigachevAV/JAQp/blob/master/Documents/DBDiogram.svg)

# As text
https://dbdiagram.io

```

Table "answer" {
  "id" integer [not null]
  "id_question" integer [not null]
  "content" text [not null]
  "is_picture" boolean [not null, default: false]
  "is_right" boolean [not null]
  "created_at" timestamp [not null]
}

Table "question" {
  "id" integer [not null]
  "content" text [not null]
  "is_picture" boolean [not null, default: false]
  "id_quez" integer [not null]
  "created_at" timestamp [not null]
}

Table "quez" {
  "id" integer [not null]
  "name" text [not null]
  "owner_id" integer [not null]
  "tag" text
  "created_at" timestamp [not null]
  "description" text
  "image" text 
}

Table "user_answer" {
  "id_question" integer [not null]
  "id_answer" integer [not null]
  "id_quez" integer [not null]
  "id_user" integer
  "created_at " timestamp [not null]
}

Table "users" {
  "id" integer [not null]
  "username" "character varying" [not null]
  "role" integer [not null, default: 0]
  "created_at" timestamp [not null]
  "password" "character varying" [not null]
  "first_name" "character varying"
  "second_name" "character varying"
  "last_name" "character varying"
  "burth_date" date
}

Ref "answer_id_question_fkey":"question"."id" < "answer"."id_question"

Ref "question_id_quez_fkey":"quez"."id" < "question"."id_quez"

Ref "quez_owner_id_fkey":"users"."id" < "quez"."owner_id"

Ref "user_answer_id_answer_fkey":"answer"."id" < "user_answer"."id_answer"

Ref "user_answer_id_question_fkey":"question"."id" < "user_answer"."id_question"

Ref "user_answer_id_quez_fkey":"quez"."id" < "user_answer"."id_quez"

Ref "user_answer_id_user_fkey":"users"."id" < "user_answer"."id_user"

```