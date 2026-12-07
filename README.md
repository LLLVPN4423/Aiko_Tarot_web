# Celestial Cat Tarot

Ứng dụng tarot trực tuyến **song ngữ Việt / English** với bộ bài tùy biến **72 lá**, phòng xem bài tương tác, và engine giải bài **deterministic (không AI/LLM)**.

**Live:** [https://pet-tarot-rose.vercel.app](https://pet-tarot-rose.vercel.app)  
**Repo GitHub:** [LLLVPN4423/Aiko_Tarot_web](https://github.com/LLLVPN4423/Aiko_Tarot_web)

## Tính năng

- **Bộ bài Celestial Cat (72 lá):** 22 Major + 13 Celestial Wands + 13 Lunar Cups + 12 Astral Swords + 12 Golden Pentacles (không mở rộng thành RWS 78)
- **Phòng xem bài:** chọn trải bài, chủ đề, độ sâu (quick / standard / deep) → xào → chọn lá → lật → giải
- **Trải bài:** 1 lá, nhiều biến thể 3 lá, 5 lá, Celtic Cross 10 lá (`?spread=` trên `/reading`)
- **Chủ đề:** tổng quát, tình cảm, công việc, tài chính, bản thân, gia đình, tâm linh
- **Giải bài rule-based:** vị trí + hướng lá + chủ đề + mô típ / tổ hợp + lời khuyên ngắn; follow-up theo session
- **Thư viện 72 lá**, nhật ký & chia sẻ (localStorage / URL hash)
- VI ↔ EN trên giao diện và nội dung bài

## Chạy local

```bash
npm install
npm run dev
```

Mở [http://localhost:3000](http://localhost:3000).

```bash
npm run build
npm run lint
npm run test:reader
```

## Stack

- Next.js 16 (App Router) · React 19 · Tailwind 4 · Framer Motion
- Deploy: Vercel
- Không backend DB; không OpenAI / Anthropic / AI Gateway

## Cấu trúc chính

```
src/app/              # /, /reading, /library, /journal, /about
src/components/       # PetTarotApp, ReadingInterpretation, HomeGateway, …
src/data/knowledge/   # knowledge base song ngữ cho engine
src/data/spreads/     # registry trải bài
src/lib/reader/       # orchestrator giải bài deterministic
public/cards/         # minh họa 72 lá
```

Chi tiết cho agent: [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md).

## Tuỳ chỉnh pet / thương hiệu

Sửa `src/config/pet.ts` (tên, tagline, tiêu đề bộ bài).

## Lưu ý đạo đức

Tarot ở đây là thực hành biểu tượng và phản tỉnh — không phải dự báo chắc chắn. Không dùng làm tư vấn y tế, pháp lý hay tài chính chuyên nghiệp.
