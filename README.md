# Bài 5 — JaCoCo (≥ 80% line coverage)

## Ý tưởng

- **`jacoco-maven-plugin`**: `prepare-agent` (chạy kèm test), `report` + `check` ở phase **`verify`**.
- Quy tắc: **LINE COVEREDRATIO ≥ 0.80** trên bundle; build fail nếu không đạt.
- **`com.lab.Main`** loại khỏi đo coverage (entry demo) để ngưỡng 80% phản ánh đúng logic nghiệp vụ đã test.
- CI: `mvn verify` trên GitHub Actions + **`upload-artifact`** thư mục `target/site/jacoco/` (mở `index.html` trong artifact).

## Chạy local

```bash
chmod +x run.sh
./run.sh
```

Sau đó có thể mở `target/site/jacoco/index.html`.
