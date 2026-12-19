# KuaiRand 실험 결과

세 모델의 최종 성능은 [테스트 성능표](final_test_metrics.csv)에서 비교할 수 있습니다. 태그를 더한 효과만 보려면 [이웃 수를 750으로 고정한 결과](analysis_k750/same_k750_metrics.csv)를 확인하세요.

| 확인할 내용 | 파일 |
|---|---|
| 검증에서 선택한 설정과 테스트에 적용한 설정 | [검증 설정](best_settings.json) · [테스트 설정](final_test_settings.json) |
| 모델별 검증 성능 | [인기순](popularity_validation_metrics.csv) · [Item-KNN](item_knn_validation_metrics.csv) · [Hybrid](hybrid_validation_metrics.csv) |
| 태그 추가 전후의 사용자별 변화 | [통계 요약](analysis_k750/paired_bootstrap_results.csv) · [시청 이력별 비교](analysis_k750/performance_by_history.csv) |
| 추천이 개선되거나 악화된 예시 | [개선 사례](analysis_k750/case_improved_top10.csv) · [하락 사례](analysis_k750/case_worsened_top10.csv) |

## 설정별 사용자 평가 파일

[Item-KNN](validation/item_knn)과 [Hybrid](validation/hybrid)에는 각 설정에서 계산한 사용자별 Recall@10과 NDCG@10이 들어 있습니다. 파일명에서 `k`는 이웃 수를, `a`는 협업 필터링 점수의 가중치를 뜻합니다. 가중치의 소수점은 `p`로 표기합니다.

- [k750_users.csv](validation/item_knn/k750_users.csv) — 이웃 750개로 평가한 Item-KNN 결과
- [k750_a0p8_users.csv](validation/hybrid/k750_a0p8_users.csv) — 이웃 750개, 가중치 0.8로 평가한 Hybrid 결과

[Item-KNN 실행 코드](../src/run_item_knn.py)와 [Hybrid 실행 코드](../src/run_hybrid.py)는 이 폴더를 자동으로 생성합니다. 실행 순서와 평가 조건은 [프로젝트 설명](../README.md)을 참고하세요.
