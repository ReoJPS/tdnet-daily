# tdnet-daily

東証の適時開示（TDnet）のうち、その日の**決算開示**の一覧と、決算短信の主要数値（XBRL のサマリーから）を平日に置く。
元は TDnet の公開ページで、ここに置くのは誰でも見られる情報だけ。直近7日ぶん。

- `latest.json` … 最新の日の集計。`as_of` より後の開示は入っていない
- `<日付>/list.md` … その日の決算開示の全件（時刻・コード・社名・種類・表題）。種類は 決算短信・決算短信の訂正・決算短信関連・決算説明資料・業績予想の修正・配当予想の修正
- `<日付>/docs.csv` … 同じ一覧の CSV（code,name,time,category,title,pdf_url）。pdf_url は TDnet の原本（31日で消える）
- `<日付>/numbers.csv` … 決算短信の主要数値を1社1行。金額は百万円・増減率は %。`fc_label` が今期予想（四半期の短信）か来期予想（通期の短信）か、
  `revised` が予想の修正の有無（四半期の短信だけ）。IFRS の `ord_mil` は税引前利益（`basis_note` に使った要素名）。PRO Market などは XBRL が無く空

読み方:

    curl -s https://raw.githubusercontent.com/ReoJPS/tdnet-daily/main/latest.json
    curl -s https://raw.githubusercontent.com/ReoJPS/tdnet-daily/main/<日付>/numbers.csv

数値は機械で抜いたもので、誤りがありうる。使う前に原本（pdf_url）で確かめること。
