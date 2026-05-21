# dltksgk1-ai.github.io
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026 미래 커리어: 블루오션 직무 가이드</title>
    <style>
        /* 20대 감성의 깔끔한 화이트 디자인 */
        :root {
            --primary-color: #333;
            --accent-color: #007AFF;
            --bg-color: #ffffff;
            --section-bg: #f9f9f9;
            --text-main: #222;
            --text-sub: #666;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, Roboto, sans-serif;
            line-height: 1.6;
            color: var(--text-main);
            background-color: var(--bg-color);
            scroll-behavior: smooth;
        }

        /* 내비게이션 바 */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid #eee;
            z-index: 1000;
            padding: 1rem 0;
        }
        .nav-container {
            max-width: 1100px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }
        .logo { font-weight: 800; font-size: 1.2rem; color: var(--accent-color); cursor: pointer; }
        .nav-menu a {
            text-decoration: none;
            color: var(--text-main);
            margin-left: 2rem;
            font-size: 0.95rem;
            font-weight: 500;
            transition: color 0.3s;
        }
        .nav-menu a:hover { color: var(--accent-color); }

        /* 섹션 공통 */
        section { padding: 100px 20px; max-width: 1100px; margin: 0 auto; }
        h2 { font-size: 2.2rem; margin-bottom: 3rem; text-align: center; font-weight: 700; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; }

        /* 직무 분석 카드 */
        .card {
            background: #fff;
            padding: 2rem;
            border-radius: 15px;
            border: 1px solid #eee;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .card:hover { transform: translateY(-5px); box-shadow: 0 10px 30px rgba(0,0,0,0.05); }
        .card h3 { color: var(--accent-color); margin-bottom: 1rem; font-size: 1.4rem; }
        .tag { display: inline-block; background: #eef6ff; color: var(--accent-color); padding: 2px 10px; border-radius: 20px; font-size: 0.8rem; font-weight: 600; margin-bottom: 1rem; }

        /* 핵심 역량 */
        .comp-box { background: var(--section-bg); padding: 2.5rem; border-radius: 20px; }
        .comp-item { margin-bottom: 1.5rem; }
        .comp-item h4 { font-size: 1.1rem; margin-bottom: 0.5rem; display: flex; align-items: center; }
        .comp-item h4::before { content: '•'; color: var(--accent-color); font-weight: bold; margin-right: 10px; }

        /* 로드맵 */
        .roadmap-list { position: relative; padding-left: 30px; border-left: 2px solid #eee; }
        .step { position: relative; margin-bottom: 3rem; }
        .step::before {
            content: '';
            position: absolute;
            left: -37px;
            top: 5px;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: var(--accent-color);
            border: 3px solid #fff;
        }
        .step h4 { font-size: 1.2rem; margin-bottom: 0.5rem; }

        /* 반응형 */
        @media (max-width: 768px) {
            h2 { font-size: 1.8rem; }
            .nav-menu { display: none; }
            section { padding: 60px 20px; }
        }
    </style>
</head>
<body>

    <nav>
        <div class="nav-container">
            <div class="logo">CAREER 2026</div>
            <div class="nav-menu">
                <a href="#analysis">분석</a>
                <a href="#competencies">핵심역량</a>
                <a href="#roadmap">로드맵</a>
            </div>
        </div>
    </nav>

    <!-- 분석 섹션 -->
    <section id="analysis">
        <h2>블루오션 직무 Top 3 분석</h2>
        <div class="grid">
            <div class="card">
                <div class="tag">인기 급상승</div>
                <h3>현장 배치 엔지니어 (FDE)</h3>
                <p>단순 코딩을 넘어 기업 현장에서 AI 에이전트를 맞춤형으로 구현하는 직종입니다 [1]. 채용 공고가 1년 사이 729% 폭증하며 빅테크의 새로운 권력으로 부상했습니다 [2, 3].</p>
            </div>
            <div class="card">
                <div class="tag">게임 체인저</div>
                <h3>AI 에이전트 서비스 전문가</h3>
                <p>단순 챗봇을 넘어 자율적으로 작업을 수행하는 '에이전트 경제'를 설계합니다 [4]. 소비자-서비스 접점을 독점하는 새로운 게이트키퍼 역할을 수행하게 됩니다 [5, 6].</p>
            </div>
            <div class="card">
                <div class="tag">미래 인프라</div>
                <h3>위성 시스템 엔지니어</h3>
                <p>우주 인프라 구축의 핵심 인력으로, 복잡한 궤도 임무를 설계하고 관리합니다 [7]. 발사 비용 하락으로 인한 위성 경제 본격화의 수혜를 직접적으로 받는 직무입니다 [8, 9].</p>
            </div>
        </div>
    </section>

    <!-- 핵심역량 섹션 -->
    <section id="competencies" style="background-color: #fafafa; width: 100vw; position: relative; left: 50%; right: 50%; margin-left: -50vw; margin-right: -50vw;">
        <div style="max-width: 1100px; margin: 0 auto; padding: 0 20px;">
            <h2>진로를 위한 핵심 역량</h2>
            <div class="grid">
                <div class="comp-box">
                    <h3>FDE & AI 전문가</h3>
                    <div class="comp-item">
                        <h4>하이브리드 기술 스택</h4>
                        <p>컴퓨터 과학, 머신러닝 지식과 더불어 고객사의 비즈니스 고충을 파악하는 컨설팅 역량이 필수입니다 [10].</p>
                    </div>
                    <div class="comp-item">
                        <h4>프로토콜 및 거버넌스 이해</h4>
                        <p>MCP(Model Context Protocol) 등 에이전트 간 통신 규약과 신뢰할 수 있는 AI 거버넌스 체계를 설계할 수 있어야 합니다 [4, 11].</p>
                    </div>
                </div>
                <div class="comp-box">
                    <h3>시스템 엔지니어링</h3>
                    <div class="comp-item">
                        <h4>다학제적 융합 능력</h4>
                        <p>통신, 우주 역학, 하드웨어 설계를 통합적으로 이해하고 리스크를 제어하는 능력이 요구됩니다 [9].</p>
                    </div>
                    <div class="comp-item">
                        <h4>보안 및 안전 최적화</h4>
                        <p>물리적 공격 및 펌웨어 취약점을 방어하는 임베디드 보안 역량과 데이터 윤리 의식이 중요해집니다 [12, 13].</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- 로드맵 섹션 -->
    <section id="roadmap">
        <h2>미래 성장 로드맵</h2>
        <div class="roadmap-list">
            <div class="step">
                <h4>STEP 1. 기술 기반 다지기 (현재 ~ 1년)</h4>
                <p>C언어, 리눅스 환경 등 시스템 기초를 학습하고 [14, 15], LLM의 기본 원리와 데이터 통합 플랫폼(Foundry, Snowflake 등) 활용법을 익힙니다 [16, 17].</p>
            </div>
            <div class="step">
                <h4>STEP 2. 도메인 특화 및 실무 프로젝트 (1년 ~ 3년)</h4>
                <p>헬스케어, 금융 등 규제 산업 특화 에이전트 구축 프로젝트를 수행합니다 [18]. 위성 시스템이나 Physical AI(로봇) 등 물리 세계와 연결된 AI 실습을 병행합니다 [9, 19].</p>
            </div>
            <div class="step">
                <h4>STEP 3. 거버넌스 및 운영 전문가로 도약 (3년 ~)</h4>
                <p>AI의 안전성(Red-Team Testing)과 윤리 원칙을 수립하고 [20, 21], 수천 개의 에이전트를 조율하는 '오케스트레이터' 모델의 운영 전문가로 거듭납니다 [4, 22].</p>
            </div>
        </div>
    </section>

    <footer style="text-align: center; padding: 40px; color: #999; font-size: 0.8rem; border-top: 1px solid #eee;">
        <p>© 2026 Future Career Guide. 모든 데이터는 제공된 소스 리포트를 기반으로 작성되었습니다.</p>
    </footer>

</body>
</html>
