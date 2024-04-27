This is the initial DB structure
```dbml

Table Users {
  id int [pk, increment]
  name varchar(255) [not null]
  email varchar(255) [not null, unique]
  cpf varchar(11) [not null, unique]
  phone varchar(13) [not null]
  password varchar(255) [not null]
}

Table InvestmentProfile {
  id int [pk, increment]
  user_id int [ref: > Users.id]
  investor_type varchar(50) [not null]
  fixed_income_goal varchar(50) [not null]
  variable_income_goal varchar(50) [not null]
}

Table InvestmentPortfolio {
  id int [pk, increment]
  user_id int [ref: > Users.id]
  asset_code varchar(255) [not null]
  asset_type varchar(255) [not null]
  purchase_price varchar(255) [not null]
  purchase_date varchar(255) [not null]
  sell_price varchar(255) [not null]
  sell_date varchar(255) [not null]
}

Table InvestmentPerformance {
  id int [pk, increment]
  portfolio_id int [ref: > InvestmentPortfolio.id]
  closing_prices json [not null]
  dividends json [not null]
}

Table TaxAndFinancialData {
  id int [pk, increment]
  portfolio_id int [ref: > InvestmentPortfolio.id]
  tax_type varchar(50) [not null]
  tax_percentage decimal(5,2) [not null]
}


Table NewsAndAnalysis {
  id int [pk, increment]
  article_type varchar(50) [not null]
  title varchar(255) [not null]
  content text [not null]
  images png [not null]
}
```

![Untitled (1)](https://github.com/YuriiSouza/seuinvestimento_backend/assets/86446634/43100ff2-ec12-42b0-889c-0dae8cfaf7f8)
