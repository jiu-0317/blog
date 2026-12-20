---
title: "{{ title }}"
authors: "{{ authors }}"
year: {{ date | format("YYYY") }}
citekey: {{ citekey }}
tags: [paper]
---

# {{ title }}
- **저자:** {{ authors }} ({{ date | format("YYYY") }})
- **Zotero 링크:** [원문 PDF 열기]({{ desktopURI }})

---

## 📝 내 요약 (재불러오기 시 유지됨)
{% persist "notes" %}
- **한 줄 요약:** 
- **내 연구와의 연결점:** 
{% endpersist %}

---

## 🖍️ 하이라이트 정리
{% set colorTitles = {
  "Yellow": "🟡 핵심 아이디어",
  "Blue": "🔵 방법론 & 아키텍처",
  "Green": "🟢 실험 결과 & 수치",
  "Red": "🔴 한계점 & 이슈",
  "Purple": "🟣 인용 & 추가 확인",
  "Orange": "🟠 기타 참고"
} %}

{% for color, list in annotations | groupby("colorCategory") %}
### {{ colorTitles[color] or color }}
{% for a in list -%}
- {% if a.annotatedText %}{{ a.annotatedText }}{% endif %}{% if a.imageRelativePath %}![[{{ a.imageRelativePath }}]]{% endif %} ([p.{{ a.page }}]({{ a.desktopURI }}))
{% if a.comment %}  - **메모:** {{ a.comment }}
{% endif -%}
{% endfor %}
{% endfor %}