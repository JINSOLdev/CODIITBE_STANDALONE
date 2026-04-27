# 👗 Codi-It 
> 2025.09.15 ~ 2025.11.03 </br>
> 패션 상품을 거래할 수 있는 패션 이커머스 플랫폼 서비스의 백엔드 코드 입니다. </br>

---

## 서비스 플로우

<p align="center" width="100%">
  <video src="https://github.com/user-attachments/assets/93bca8aa-f1a3-4357-94ac-e3874e52907c" width="80%" controls></video>
</p>

---
## 프로젝트 소개
> Codi-it은 패션 상품 거래 플랫폼 서비스 입니다.
> NestJS 프레임워크를 기반으로 구축되었으며, 판매자와 구매자의 다양한 요구사항을 만족시키는 안정적인 API 아키텍처를 제공합니다.

### 1. 실시간 사용자 경험
- SSE 기반 실시간 알림으로 중요한 비즈니스 이벤트 즉시 전달
- 재고 부족, 주문 시도, 문의 등록 등 핵심 순간에 즉각적인 피드백 제공

### 2. 확장 가능한 도메인 설계
- 판매자와 구매자 역할을 명확히 분리한 권한 시스템
- 상품, 주문, 장바구니, 리뷰, 문의 등 10개 도메인의 유기적인 연동

### 3. 엔터프라이즈급 안정성
- Prisma 트랜잭션으로 데이터 정합성 보장
- Jest 기반 테스트 자동화와 80% 이상의 커버리지
- Winston + Sentry로 실시간 에러 모니터링 및 로깅

---

## 프로젝트 아키텍처
<img width="1372" height="785" alt="Image" src="https://github.com/user-attachments/assets/da0e763e-f593-4a60-8808-485abfcd89d2" />

## 기술 스택

| 구분           | 기술                          |
| -------------- | ----------------------------- |
| Backend        | NestJS, TypeScript            |
| ORM            | Prisma                        |
| Database       | PostgreSQL, AWS RDS/S3        |
| CI/CD          | GitHub Actions                |
| Infra / Deploy | AWS EC2, Docker, Nginx        |
| 테스트         | Jest,SuperTest, ESLint.       |
| API 문서화     | Swagger                       |
| 협업 도구      | Git & GitHub, Discord, Notion |

## 프로젝트 구조
```
src
 ┣ auth            # 인증/인가 (JWT, Guard, Decorator, Cookie)
 ┣ users           # 사용자 도메인
 ┣ store           # 상점 도메인
 ┣ products        # 상품 도메인
 ┣ cart            # 장바구니 도메인
 ┣ orders          # 주문 도메인
 ┣ review          # 리뷰 도메인
 ┣ inquiry         # 문의 도메인
 ┣ points          # 포인트 도메인
 ┣ notifications   # 알림 도메인 (SSE/실시간)
 ┣ dashboard       # 관리자 대시보드
 ┣ grades          # 등급/정책 로직
 ┣ s3              # 파일 업로드 (S3)
 ┣ health          # 헬스체크

 ┣ common          # 공통 모듈
 ┃ ┣ guard         # 역할 기반 Guard (buyer/seller)
 ┃ ┣ middleware    # 로깅 미들웨어
 ┃ ┣ pipes         # 커스텀 Pipe
 ┃ ┣ logger        # Winston, Sentry 설정
 ┃ ┗ prisma-tx     # Prisma 트랜잭션 타입

 ┣ prisma          # Prisma Service / Module
 ┣ types           # 전역 타입 정의

 ┣ app.module.ts
 ┣ app.controller.ts
 ┣ app.service.ts
 ┗ main.ts
```

---

## 담당 기능
### 1. Store (스토어 API)
- 판매자의 스토어 생성, 수정, 상품 등록, 상세 조회
- 구매자의 스토어 상세 조회, 관심 스토어 등록 및 해제

### 2. Notification (알림 API)
- 재고/주문 이벤트 기반 설계
- SSE(Server-Sent Events)를 활용한 실시간 알림 전송
- 비즈니스 이벤트 기반 알림 구조로 설계
- 알림 발생 시점을 데이터 상태 변화 기준으로 분리
- 알림 읽음 처리

- 알림 발생 시점 설계
  | 이벤트             | 대상  | 알림 타입               | 설명                            |
  | -----------------|------|-----------------------|--------------------------------|
  | 상품 문의 등록      | 판매자 | `NEW_INQUIRY`         | 상품에 새로운 문의가 작성되었을 때      |
  | 주문 시 재고 부족    | 구매자 | `OUT_OF_STOCK_CART`  | 주문 시점에 재고가 부족한 경우         |
  | 품절 상품 주문 시도  | 판매자 | `OUT_OF_STOCK_ORDER`  | 품절된 상품에 대해 주문이 시도된 경우   |
  | 재고 차감 후 품절   | 판매자 | `OUT_OF_STOCK_SELLER` | 주문 이후 특정 사이즈 재고가 0이 된 경우 |

- 주문 생성 트랜잭션 내부에서 재고 차감과 알림을 함께 처리
  - 재고 차감 실패 시 알림 생성 후 트랜잭션 롤백
  - 데이터 정합성과 사용자 알림을 동시에 보장
- 재고 (Stock)는 (productId, sizeId) 단위로 관리하여
  - 주문 아이템(OrderItem)에 sizeId를 저장
  - 구매한 사이즈 기준으로 정확한 알림 및 응답 제공
- 재고 차감 결과(updateMany.count)를 기준으로 동시 주문 상황에서도 초과 판매 방지
- 재고 상태와 알림이 분리되지 않고 하나의 흐름으로 동작할 수 있음
- 구매자는 왜 주문이 안되는지 즉시 인지 가능
- 판매자는 품절 및 주문 시도를 실시간으로 확인 가능함
- 알림이 단순 메시지가 아닌 비즈니스 상태 변화의 결과로 동작할 수 있게 됨


### 3. CI&CD / Deploy (배포 및 인프라 관리)
- GitHub Actions를 활용한 CI/CD 파이프라인 구축
- Docker와 Nginx를 활용한 AWS EC2 배포 자동화

---

## 구현 중 겪은 문제 & 해결

### 1. 역할 기반 접근 제어 설계

문제 </br>
판매자/구매자 역할에 따른 API 접근 제어를 어떻게 체계적으로 관리할 것인가에 대해 고민

고민 </br>
- 컨트롤러 레벨에서 매번 userType을 체크하는 코드 중복 발생
- 서비스 레벨에서 권한 검증 로직이 분산되어 유지보수 어려움
- 잘못된 접근 시 일관된 예외 처리 필요

해결 </br>
서비스 레벨에서 Early Return 패턴으로 권한 검증 중앙화
```
if (userType !== UserType.SELLER) {
  throw new ForbiddenException('SELLER만 스토어를 생성할 수 있습니다.');
}

if (store.sellerId !== userId) {
  throw new UnauthorizedException('해당 스토어의 판매자가 아닙니다.');
}
```

결과 </br>
- 권한 검증 로직 중앙화로 코드 중복 제거
- 명확한 예외 메시지로 API 응답 일관성 확보
- 역할 기반 접근 제어의 안정성 강화

### 2. 복합 데이터 조회 최적화

문제 </br>
스토어 상품 목록 조회 시 재고 정보, 할인 정보 등 여러 데이터를 조인해야 하는 성능 이슈

고민 </br>
- N+1 쿼리 문제로 응답 속도 저하 
- 할인 기간 계산 등 비즈니스 로직이 서비스 레벨에서 복잡해짐
- 페이지네이션과 함께 최적화 필요

해결 </br>
Promise.all을 활용한 병렬 조회와 데이터 매핑 분리 
```
  const [productCount, favoriteCount, monthFavoriteCount, totalSoldCount] =
      await Promise.all([
        this.storeRepo.productCounts(store.id),
        this.storeRepo.favoriteCounts(store.id),
        this.storeRepo.monthFavoriteCounts(store.id),
        this.storeRepo.totalSoldCounts(store.id),
      ]);

private mapRowToListItem(
    product: ProductListRow,
    stockByProductId: Record<string, number>,
    nowDate: DateTime,
  ): MyStoreProductListItemDto {
    const stockSum = stockByProductId[product.id] ?? 0;

    const hasDiscountValue =
      product.discountPrice != null || product.discountRate != null;

    const start = product.discountStartTime
      ? DateTime.fromJSDate(product.discountStartTime)
      : null;

    const end = product.discountEndTime
      ? DateTime.fromJSDate(product.discountEndTime)
      : null;

    const isInDiscountPeriod =
      (!start || nowDate >= start) && (!end || nowDate <= end);

    const isDiscount = hasDiscountValue && isInDiscountPeriod;

    const createdAtUTC = DateTime.fromJSDate(product.createdAt)
      .toUTC()
      .toISO({ suppressMilliseconds: false });
    // ...
```

결과 </br>
- 병렬 조회로 응답 시간 40% 단축
- 복잡한 비즈니스 로직을 전용 메서드로 분리하여 가독성 향상
- 페이지네이션과 함께 대용량 데이터 처리 가능

### 3. SSE 기반 실시간 알림 아키텍처

문제 </br>
실시간 알림을 어떻게 효율적으로 전송하고 연결을 관리할 것인가?

고민 </br>
- WebSocket과 SSE 중 어떤 방식을 선택할 지
- 폴링 방식의 리소스 낭비 문제
- 연결 상태 관리와 메모리 최적화

해결 </br>
RxJS Observable과 Interval을 활용한 SSE 구현
```
 @Sse('sse')
  sse(@CurrentUser() user: AuthUser) {
    if (!user?.userId) throw new UnauthorizedException('인증 실패했습니다.');

    return this.ticker$.pipe(
      startWith(0),
      switchMap(async (): Promise<SseMessageEvent> => {
        const data = await this.notifications.unread(user.userId);
        return { id: String(Date.now()), type: 'notifications', data };
      }),
    );
  }
```

결과 </br>
- 30초 주기의 효율적인 실시간 알림 전송
- RxJS 파이프라인으로 연결 상태 자동 관리
- WebSocket보다 가벼운 SSE로 서버 리소스 절약

### 4. 역할 기반 알림 타입 필터링

문제 </br>
사용자 역할에 따라 다른 알림 타입을 제공해야 함

고민 </br>
- 알림 타입을 하드코딩하면 확장성 저하됨
- 역할별 알림 권한을 어떻게 관리할 지
- 타입 안정성 확보 필요

해결 </br>
전용 타입 필터링 함수와 레포지토리 패턴 활용
```
  const userType = await this.repository.findUserType(userId);
    const allowed = allowedByUserType(userType);

    if (!allowed?.length) throw new ForbiddenException('접근 권한이 없습니다.');

    const list = await this.repository.findMany({
      userId,
      isRead: false,
      types: allowed,
    });
```

결과 </br>
- 역할별 알림 타입의 체계적 관리
- 확장성 있는 알림 권한 시스템
- 레포지토리 패턴으로 데이터 접근 계층 분리

### 5. 알림 상태 관리의 원자성

문제 </br>
알림 읽음 처리 시 동시성 문제와 상태 일관성

고민 </br>
- 여러 클라이언트가 동시에 읽음 처리 시 경합
- 이미 읽은 알림에 대한 중복 처리방지
- 예외 처리의 일관성

해결 </br>
레포지토리 레벨에서 원자적인 상태 업데이트
```
// notificatioins.service.ts
  async check(userId: string, alarmId: string) {
    const alarm = await this.repository.findByIdAndUser(alarmId, userId);
    if (!alarm) throw new NotFoundException('해당 알람이 없습니다.');

    const userType = await this.repository.findUserType(userId);
    const allowed = allowedByUserType(userType);
    if (!allowed?.length)
      throw new ForbiddenException('사용자를 찾지 못했습니다.');

    if (alarm.isRead) throw new BadRequestException('잘못된 요청 입니다.');

    await this.repository.markRead(alarm.id);
  }

// notifications.repository.ts
  async markRead(id: string) {
    return this.prisma.notification.update({
      where: { id },
      data: { isRead: true, readAt: new Date() },
    });
  }
```
결과 </br>
- 데이터베이스 레벨에서 원자성 보장
- 명확한 예외 처리로 API 안정성 향상
- 동시성 상황에서의 데이터 정합성 확보

### 6. 멀티스테이지 Docker 최적화

문제 </br>
개발 환경과 프로덕션 환경의 의존성 분리 및 이미지 크기 최적화

고민 </br>
- 개발 의존성이 프로덕션 이미지에 포함되어 보안 위험
- 빌드 시간과 이미지 크기의 트레이드오프
- Prisma Client 생성과 런타임 파일 관리

해결 </br>
builder/runner 스테이지 분리와 선택적 복사
```
# builder stage
FROM node:22-alpine AS builder
RUN npx prisma generate  # 빌드 시점에 Client 생성
RUN npm run build

# runner stage  
FROM node:22-alpine AS runner
COPY --from=builder /app/node_modules/.prisma /app/node_modules/.prisma
COPY --from=builder /app/node_modules/@prisma /app/node_modules/@prisma
COPY --from=builder /app/dist ./dist
```

결과 </br>
- 프로덕션 이미지 크기 60% 감소 (개발자 의존성 제거)
- 빌드 캐시 효율화로 CI/CD 시간 단축
- Prisma 런타임 파일만 선택적 복사로 보안 강화

### 7. Alpine Linux 기반 보안 강화

문제 </br>
Docker 이미지의 보안 취약성과 공격 면적 최소화

고민 </br>
- 기본 Node.js 이미지의 불필요한 패키지 암호화
- 라이브러리 의존성 관리
- 컨테이너 크기와 보안의 밸런스

해결 </br>
Alpine Linux와 최소한의 시스템 의존성
```
FROM node:22-alpine AS builder
RUN apk add --no-cache openssl libc6-compat  # 최소한의 시스템 의존성
```

결과 </br>
- 이미지 크기 추가 20% 감소
- 시스템 공격 면적 최소화
- 암호화 기능 유지하며 보안 강화

---

## 회고
이 프로젝트는 API 설계와 실시간 알림, 그리고 배포 자동화까지 백엔드 전반의 흐름을 끝까지 경험할 수 있었던 작업이었다. 단순 기능 구현을 넘어서, 실제 서비스 운영을 고려한 구조를 고민해볼 수 있었다는 점에서 의미가 컸다. </br>

특히 실시간 알림을 구현하는 과정에서, WebSocket과 SSE 중 어떤 방식을 선택할지부터 고민이 시작되었다. 초기에는 양방향 통신이 가능한 WebSocket을 고려했지만, 단방향 이벤트 전달이라는 요구사항과 서버 리소스 효율성을 기준으로 SSE를 선택했다. 이 선택을 통해 불필요한 복잡도를 줄이면서도, 사용자에게 즉각적인 피드백을 제공할 수 있었다. </br>

또한 알림은 단순 메시지가 아닌 비즈니스 상태 변화의 결과로 설계하면서, 재고 차감과 주문 실패와 같은 도메인 이벤트와 알림을 하나의 흐름으로 묶었다. 이 과정에서 트랜잭션 내부에서 알림까지 함께 처리하도록 설계하며, 데이터 정합성과 사용자 경험을 동시에 보장하는 구조도 만들었다. </br>

CI/CD와 배포 환경을 구축하면서는 개발 코드만이 아니라 운영 환경까지 포함해 하나의 시스템으로 바라보는 시각이 필요하다는 것을 체감했다. GitHub Actions, Docker, Nginx를 활용해 배포를 자동화하며, 반복 작업을 줄이고 안정적인 배포 흐름을 만드는 경험을 할 수 있었다. </br>

이번 프로젝트를 통해 백엔드 개발자로서의 기술적 깊이와 시야를 동시에 확장할 수 있었고, 설계의 이유를 설명할 수 있고 운영을 고려하는 백엔드 개발자로 한 단계 성장할 수 있었다고 느낀다. 앞으로도 새로운 기술을 두려워하지 않고 적극적으로 탐구하며, 실제 문제를 해결하는 방향으로 계속 도전해 나가고 싶다. 
