# 38장. 크로마틴 유전자 — CHD8, ADNP, ARID1B

앞 장에서 시냅스의 뼈대, 접착, 가소성을 담당하는 유전자들을 다루었다면, 이 장에서는 그 유전자들이 발현되는 환경 자체를 만드는 유전자, 크로마틴 리모델러를 다룬다. 크로마틴 리모델러는 DNA의 감김 상태를 조절해 수천 개의 다른 유전자가 읽힐지 말지를 결정한다. 개별 시냅스 유전자 하나가 교란되면 그 유전자의 기능만 달라지지만, 크로마틴 리모델러가 교란되면 수천 개의 하류 유전자가 한꺼번에 달라질 수 있다. 그래서 크로마틴 유전자의 변이는 효과 범위가 넓고, 자폐스펙트럼장애와 지적장애, 거대두증 등 여러 표현형이 함께 나타나는 경향이 있다.


# CHD8 — 가장 많이 연구된 자폐 유전자

CHD8(Chromodomain Helicase DNA Binding Protein 8)은 자폐스펙트럼장애 유전학에서 초기에 반복 확인된 위험 유전자의 하나다. 2012년 첫 엑솜 시퀀싱 연구들에서부터 신생변이가 반복적으로 발견되었다. CHD8 단백질은 히스톤에 결합해 크로마틴을 물리적으로 밀어내는 ATP 의존적 리모델러로, 특정 유전자 앞의 크로마틴을 열어 전사 조절 인자가 접근하도록 한다.

<iframe src="../assets/animations/chd8-histone-slide.html" title="CHD8이 히스톤을 밀어 가려진 DNA를 드러내는 과정을 보여 주는 애니메이션" loading="lazy" style="display:block;width:100%;height:464px;margin:1.5em 0 1em;border:0">

![히스톤이 옆으로 밀려나 드러난 DNA에 전사 조절 인자가 붙고 유전자가 읽히는 모습](../assets/animations/chd8-histone-slide.png)

</iframe>

위 애니메이션은 CHD8이 히스톤 한 덩어리를 미는 과정을 확대한 것이다. DNA는 히스톤을 두 바퀴 가까이 감고 있어서, 전사 조절 인자가 붙을 자리가 그 안에 들어가면 가려진다. CHD8은 세포의 연료인 ATP를 쓰면서 DNA를 조금씩 끌어당긴다. 그러면 한쪽에서는 DNA가 새로 감기고 다른 쪽에서는 같은 길이만큼 풀려나므로, DNA는 제자리에 있고 히스톤만 옆으로 옮겨 간다. 감는 자리가 바뀌었을 뿐 DNA의 글자는 그대로다. ATP 하나에 글자 한 쌍이라는 비율은 CHD8과 같은 무리에 속하는 효모 단백질의 연구에서 나온 것이고, 옮겨 간 거리는 설명을 위한 예다.

Gompers et al. (2017) 연구는 Chd8 유전자의 한쪽 복사본만 비활성화한 마우스(Chd8+/- 마우스)에서 거대두증, 불안 유사 행동, 그리고 신경 전구세포에서 1,756개 유전자의 발현 변화를 관찰했다. 눈에 띄는 점은 CHD8이 직접 결합하는 유전체 위치가 다른 자폐 위험 유전자의 프로모터에 몰려 있다는 사실이었다. CHD8은 다른 자폐 유전자들의 발현을 직접 조절하는 상위 조절자(upstream regulator)다. 크로마틴 리모델러 변이의 효과가 광범위한 것도 이 때문이다. 하나의 유전자를 교란했는데 수천 개의 유전자가 영향을 받는 이유는, 그 하나의 유전자가 다른 유전자들의 발현을 조절하는 마스터 스위치이기 때문이다.

<iframe src="../assets/animations/chd8-many-genes.html" title="CHD8의 양이 줄 때 변화가 여러 유전자로 번지는 과정을 보여 주는 애니메이션" loading="lazy" style="display:block;width:100%;height:548px;margin:1.5em 0 1em;border:0">

![CHD8 유전자 한 벌만 작동하는 마우스의 앞뇌에서 발현이 달라진 유전자 510개를 유전자 11,936개 가운데 표시한 그림](../assets/animations/chd8-many-genes.png)

</iframe>

위 애니메이션은 유전자 하나의 변화가 여러 유전자로 번지는 까닭을 보여준다. CHD8 단백질이 줄면 CHD8이 붙던 유전자의 RNA가 먼저 달라진다. 그 유전자가 다른 유전자를 조절하는 단백질을 만든다면, CHD8이 붙지 않는 유전자까지 이어서 달라진다. 이때 RNA가 줄어드는 유전자도 있고 늘어나는 유전자도 있으며 그대로인 유전자도 있다. 마지막 그림의 수는 Gompers et al. (2017) 연구가 여러 발달 시기의 마우스 앞뇌에서 얻은 것으로, 살펴본 유전자 11,936개 가운데 510개가 통계 기준(FDR 5%)을 넘었고 하나하나의 변화는 대부분 1.5배에 못 미쳤다. 유전자 A부터 I까지와 RNA의 수, 색칠한 네모의 자리는 설명을 위한 예다.

CHD8의 용량 민감성은 최근 연구에서 다시 확인되었다. "기능 획득과 기능 상실" 장에서 다루는 용량 문제와 직접 연결되는 발견인데, Kawamura et al. (2025) 연구는 CHD8의 중복(duplication), 즉 복사본이 하나 더 늘어나는 변이가 결실과 정반대의 표현형을 만들어냄을 보여주었다. CHD8 결실(반수 불충분)은 거대두증과 자폐스펙트럼장애를 일으키는데, CHD8 중복은 오히려 소두증(작은 머리)과 과잉 행동을 보였다. 같은 유전자의 양이 줄어드는 것과 늘어나는 것이 정반대의 결과로 이어지는 이 거울상 현상은, "신생 구조 변이의 발견" 장에서 다룬 7q11.23 사례와 같은 원리다. 유전자 용량이 뇌 발달에서 얼마나 정밀하게 조절되어야 하는지를 보여주는 또 하나의 증거다.

CHD8의 미스센스 변이(단백질의 아미노산 하나가 바뀌는 변이)는 해석이 특히 어렵다. Shiraishi et al. (2024) 연구는 자폐 진단군에서 발견된 CHD8 미스센스 변이를 마우스에 넣어 체계적으로 검증했고, 높은 병원성 점수를 가진 변이만이 자폐 유사 행동을 일으켰다는 결과를 얻었다. 더 중요한 발견은 병원성 미스센스 변이가 두 가지 서로 다른 기전으로 작동한다는 것이었다. 하나는 크로마틴 리모델링 활성(ATPase 기능)의 감소, 다른 하나는 보통은 결합하지 않는 유전체 위치에 잘못 결합하는 예상과 다른 DNA 결합이다. 이 결과는 자폐 진단군에서 발견되는 CHD8 미스센스 변이의 대다수가 자폐와 관계없이 우연히 발견된 것일 수 있음을 시사하며, 변이의 병원성을 신중하게 판단해야 함을 경고한다.

<iframe src="../assets/animations/chd8-missense.html" title="CHD8의 미스센스 변이 세 가지가 하는 일을 비교하는 애니메이션" loading="lazy" style="display:block;width:100%;height:525px;margin:1.5em 0 1em;border:0">

![변이가 없는 CHD8과 미스센스 변이가 있는 CHD8 세 가지가 히스톤을 미는 모습의 비교](../assets/animations/chd8-missense.png)

</iframe>

위 애니메이션은 이 연구가 시험한 미스센스 변이 가운데 세 가지를 변이가 없는 CHD8과 나란히 놓았다. 910번째 아미노산이 바뀐 단백질은 히스톤을 변이가 없는 단백질만큼 밀었고 마우스의 행동도 다르지 않았다. 1,242번째가 바뀐 단백질은 DNA에 붙기는 하지만 히스톤을 거의 밀지 못했다. 1,072번째가 바뀐 단백질은 히스톤을 잘 밀지만 보통은 붙지 않는 자리에도 붙었고, 행동의 차이는 수컷에서 나타났다. 세 변이는 모두 자폐 진단군에서 발견되었지만 하는 일은 이렇게 다르다. 그래서 검사 결과에 CHD8 미스센스 변이가 적혀 있다는 것만으로는 그 변이가 자폐의 원인인지 알 수 없다. 유전자 A와 B, 히스톤이 밀린 거리는 설명을 위한 예다.

Villa et al. (2022) 연구는 인간 뇌 오가노이드에서 CHD8 반수 불충분이 억제성 뉴런의 가속 생산과 흥분성 뉴런의 지연 생산을 초래함을 보여주었다("뇌 오가노이드와 어셈블로이드" 장에서 다루었다). 이 흥분/억제 불균형은 시간에 따라 달라졌는데, 발달 초기에 두드러졌다가 후기에는 부분적으로 보상되는 양상이었다.


# ADNP — 자폐에서 가장 흔한 단일 유전자 원인 중 하나

ADNP(Activity-Dependent Neuroprotective Protein)는 ChAHP라는 크로마틴 복합체의 구성원으로, 특정 유전체 영역의 접근성을 조절한다. ADNP의 기능 상실 변이는 헬스마우어-사이드로우 증후군(Helsmoortel-Van der Aa syndrome)을 일으키며, 이 증후군은 자폐스펙트럼장애, 지적장애, 안면 이형, 그리고 다양한 의학적 동반 소견을 특징으로 한다. ADNP 변이는 대규모 엑솜 연구에서 자폐스펙트럼장애의 가장 흔한 단일 유전자 원인 중 하나로 확인되었다.

Clemot-Dupont et al. (2025) 연구는 최초의 조건부 Adnp 녹아웃 마우스(conditional knockout mouse)를 만들어 ADNP가 뇌 발달에서 어떤 역할을 하는지 밝혔다. 기존에는 ADNP 전체 녹아웃이 배아 치사(embryonic lethal)여서 뇌 발달에서의 역할을 연구하기 어려웠는데, 대뇌 피질에서만 선택적으로 Adnp를 비활성화하는 조건부 녹아웃을 만들어 이 문제를 해결했다. 단일 세포 RNA 시퀀싱과 CUT&RUN-seq(크로마틴 결합 단백질 매핑 기술)을 사용한 분석에서, ADNP가 피질 상층 뉴런의 생산에 필요하며 다른 자폐 위험 유전자들의 발현을 조절한다는 것이 확인되었다.


# ARID1B — BAF 복합체의 핵심

ARID1B는 BAF(SWI/SNF) 복합체라는 크로마틴 리모델링 기구의 구성원이다. BAF 복합체는 여러 단백질이 모여 하나의 거대 기계를 형성해 크로마틴을 리모델링하는데, ARID1B는 이 기계가 유전체의 어느 위치에서 작동할지를 결정하는 주소 판독기 역할을 한다. Li et al. (2023) 연구의 CHOOSE 오가노이드 스크리닝에서 ARID1B가 교란되면 배쪽 전구세포가 확장된다는 것이 발견되었는데, 이는 세포 운명 결정이 교란되어 특정 뉴런 유형이 과잉 생산됨을 의미한다.

<iframe src="../assets/animations/baf-arid1b-seat.html" title="여러 단백질이 모여 BAF 복합체가 되는 과정과 ARID1B의 자리를 보여 주는 애니메이션" loading="lazy" style="display:block;width:100%;height:518px;margin:1.5em 0 1em;border:0">

![여러 단백질이 모인 BAF 복합체에서 ARID1B가 있는 자리와, ARID1B 유전자 한 벌만 작동할 때 복합체의 구성](../assets/animations/baf-arid1b-seat.png)

</iframe>

위 애니메이션은 BAF 복합체가 만들어지는 순서를 따라간다. 바탕을 이루는 단백질이 먼저 모이고, 그 가운데에 ARID1B가 들어가야 ATP로 움직이는 부분이 붙을 수 있다. 스스로 히스톤을 밀지 않는 단백질의 변이가 크로마틴 조절에 영향을 주는 까닭이 여기에 있다. 같은 자리에는 ARID1B와 닮은 ARID1A가 들어가기도 하고, 한 복합체에 둘이 함께 들어가지는 않는다. ARID1B 유전자 한 벌이 기능을 잃으면 ARID1B가 들어간 복합체는 줄어들지만 없어지지는 않으며, ARID1A가 들어간 복합체도 남아 있다. 단백질의 모양과 수, 복합체 열두 개는 설명을 위해 단순하게 그린 것이고, ARID1B가 복합체를 유전체의 어느 자리로 이끄는지는 이 그림에 담지 않았다.

CHD8, ADNP, ARID1B라는 세 유전자는 각각 다른 크로마틴 복합체에 속하지만, 공통적으로 뇌 발달 초기의 유전자 발현 프로그램을 조절한다. 이 유전자들의 변이가 시냅스 유전자의 변이와 결국 비슷한 표현형(자폐스펙트럼장애)으로 이어지는 이유는, 크로마틴 조절이 시냅스 유전자의 발현을 상위에서 통제하기 때문이다. 지금까지 살펴본 유전자들에서 변이는 대부분 기능의 상실을 의미했다. 하지만 같은 유전자의 변이가 기능을 상실시키느냐 강화하느냐에 따라 전혀 다른 질환이 나타날 수 있다면 어떻게 될까?

# 이 장을 삶으로 옮길 때

CHD8, ADNP, ARID1B 같은 크로마틴 유전자는 많은 유전자의 발현을 조절하므로 표현형이 넓게 나타날 수 있다. 그래서 가족은 하나의 유전자 결과를 들었을 때, 자폐 특성과 성장, 수면, 위장관, 뇌전증, 발달 지연 같은 여러 영역을 함께 점검할 필요가 있다. 그러나 폭넓은 영향이라는 말이 곧 정해진 미래를 뜻하지는 않는다. 같은 유전자라도 변이의 종류와 위치, 양적유전 배경, 환경과 지원에 따라 생활 모습이 달라질 수 있다. 당사자와 부모에게 유용한 정보는 어떤 건강 문제를 미리 살피고 어떤 지원을 받을지에 대한 계획이다. 이 장의 유전자별 설명은 예측보다 준비를 위한 도구로 읽혀야 한다.


## 참고문헌

Clemot-Dupont, S., et al. (2025). ADNP conditional knockout reveals ChAHP complex requirement for upper-layer neuron expansion in neocortical neurogenesis. *Proceedings of the National Academy of Sciences*, 122(3), e2405981122. doi:10.1073/pnas.2405981122

Gompers, A. L., Su-Feher, L., Elber, C., et al. (2017). Germline Chd8 haploinsufficiency alters brain development in mouse. *Nature Neuroscience*, 20(8), 1062-1073. doi:10.1038/nn.4592

Kawamura, A., et al. (2025). CHD8 duplication causes behavioral hyperactivity, microcephaly, and abnormal cortical neurogenesis. *Science Advances*. doi:10.1038/s41467-025-59853-5

Shiraishi, M., et al. (2024). CHD8 missense mutations in autism: functional dissection of pathogenic mechanisms. *Nature Neuroscience*. doi:10.1038/s41380-024-02491-y

Li, C., Fleck, J. S., Martins-Costa, C., et al. (2023). Single-cell brain organoid screening identifies developmental defects in autism. *Nature*, 621(7978), 373-380. doi:10.1038/s41586-023-06473-y

Villa, C. E., Cheroni, C., Stillitano, G., Testa, G., et al. (2022). CHD8 haploinsufficiency links autism to transient alterations in excitatory and inhibitory trajectories. *Cell Reports*, 39(1), 110615. doi:10.1016/j.celrep.2022.110615
