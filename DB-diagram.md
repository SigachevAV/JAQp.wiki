# As SVG

![Documents/DBDiogram.svg](https://github.com/SigachevAV/JAQp/blob/master/Documents/DBDiogram.svg)

# As text
https://dbdiagram.io

```
Table quez {
  id_quez integer [primary key]
  name text [not null]
  owner_id integer [not null]
  created_at timestamp [not null]
  tag text
}

Table users {
  id integer [primary key]
  username varchar [not null]
  role integer [not null, default:0]
  created_at timestamp [not null]
}

Table question {
  id_question integer [primary key]
  contetn text [not null]
  is_picture boolean [not null]
  id_quez integer [not null]
  created_at timestamp [not null]
}

Table answer {
  id_question integer [not null]
  id_answer integer [primary key]
  contetn text [not null]
  is_picture boolean [not null]
  is_right boolean 
  created_at timestamp [not null]
}

Table user_answer {
  id_question integer [not null]
  id_answer integer [not null]
  id_quez integer [not null]
  id_user integer
  created_at timestamp [not null]
}

Ref: quez.owner_id < users.id

Ref: quez.id_quez > question.id_quez

Ref: answer.id_question < question.id_quez

Ref: user_answer.id_question <> question.id_question
Ref: user_answer.id_answer <> answer.id_answer
Ref: user_answer.id_quez <> quez.id_quez
Ref: user_answer.id_user <> users.id

```