# ezv_for_utau v1.0.0

First release. / 첫 릴리스입니다.

## English

A neural-vocoder UTAU resampler for OpenUtau (classic renderer),
powered by the EZSing pc-ansf-next vocoder — the same engine as
ezv_for_diffsinger v2.0.

- Works with ordinary UTAU voicebanks (CV / VCV / CVVC) — no
  conversion, no retraining. `.frq` files are used for voicing when
  present.
- Realtime rendering on CPU (resident server + per-source analysis
  cache).
- Sample-exact note lengths, sub-frame oto alignment, and
  phase-warmed note heads — engineered against boundary clicks at
  CVVC joins.
- `P` flag (normalize / peak compressor, 0–100, default 86) — wired
  to OpenUtau's built-in `norm` expression, same formula as the
  built-in worldline resampler.

**Install**: unzip `ezresampler_v1.0.zip`, copy the `ezresampler`
folder into `OpenUtau/Resamplers/`, pick it as the resampler on a
CLASSIC track. Windows x64, no GPU needed.

## 한국어

OpenUtau 클래식 렌더러용 뉴럴 보코더 UTAU 리샘플러입니다.
ezv_for_diffsinger v2.0과 같은 EZSing pc-ansf-next 엔진으로
렌더합니다.

- 일반 UTAU 보이스뱅크(CV/VCV/CVVC)를 변환·재학습 없이 그대로 사용.
  `.frq`가 있으면 유/무성 판정에 사용합니다.
- CPU 실시간 렌더 (상주 서버 + 소스별 분석 캐시).
- 샘플 정확 노트 길이, 서브프레임 oto 정렬, 위상 워밍업 노트 머리 —
  CVVC 접합부 클릭을 설계 단계에서 차단했습니다.
- `P` 플래그 (노멀라이즈/피크 컴프레서, 0–100, 기본 86) — OpenUtau
  내장 `norm` 익스프레션과 연결, 내장 worldline과 같은 공식입니다.

**설치**: `ezresampler_v1.0.zip`을 풀고 `ezresampler` 폴더를
`OpenUtau/Resamplers/`에 복사한 뒤, CLASSIC 트랙의 리샘플러로
선택하세요. Windows x64, GPU 불필요.
