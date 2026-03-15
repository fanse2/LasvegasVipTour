<template>
  <header class="w-100">
    <div
      class="vip-banner text-white py-3"
      style="background: linear-gradient(to right, #000080, #1e90ff)"
    >
      <div class="container">
        <div class="row align-items-center">
          <div class="col-md-6 text-center text-md-start mb-3 mb-md-0">
            <h1 class="fw-bold mb-0">라스베가스 VIP 한인 관광</h1>
            <p class="mb-0 fs-5 italic">www.LasVegasVipTour.com</p>
          </div>

          <div class="col-md-6 text-center text-md-end">
            <div class="d-inline-block text-start me-3 align-middle">
              <p class="mb-0 small">한국어 안내 전화</p>
              <h4 class="fw-bold mb-0">1-702-374-8656</h4>
              <span class="badge bg-warning text-dark fw-bold px-3 py-1 mt-1">Since 2010</span>
            </div>
            <div
              class="d-inline-block align-middle bg-warning p-2 rounded-3 text-dark text-center"
              style="min-width: 80px"
            >
              <div class="fw-bold small">TALK</div>
              <div class="small" style="font-size: 0.7rem">ID:steve7</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <nav
      class="navbar navbar-expand-lg navbar-light bg-white border-bottom border-primary border-3 py-0"
    >
      <div class="container">
        <button
          class="navbar-toggler my-2"
          type="button"
          data-bs-toggle="collapse"
          data-bs-target="#vipNavbar"
        >
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse justify-content-center" id="vipNavbar">
          <ul class="navbar-nav w-100 justify-content-between text-center fw-bold">
            <li class="nav-item border-bottom border-primary border-4 py-2">
              <a class="nav-link text-primary" href="#">주요안내</a>
            </li>
            <li class="nav-item py-2"><a class="nav-link" href="#">관광안내</a></li>
            <li class="nav-item py-2"><a class="nav-link" href="#">골프안내</a></li>
            <li class="nav-item py-2"><a class="nav-link" href="#">쇼티켓안내</a></li>
            <li class="nav-item py-2"><a class="nav-link" href="#">호텔안내</a></li>
            <li class="nav-item py-2"><a class="nav-link" href="#">쇼핑안내</a></li>
            <li class="nav-item py-2"><a class="nav-link" href="#">컨벤션안내</a></li>
          </ul>
        </div>
      </div>
    </nav>
  </header>
</template>

<style scoped>
/* 기울임꼴 및 커스텀 스타일 */
.italic {
  font-style: italic;
}
.nav-link {
  color: #333;
  padding: 1rem 0.5rem !important;
  transition: all 0.3s;
}
.nav-link:hover {
  color: #000080;
}
/* 모바일에서 메뉴 간격 조정 */
@media (max-width: 991.98px) {
  .navbar-nav .nav-item {
    border-bottom: 1px solid #eee;
  }
}
</style>
