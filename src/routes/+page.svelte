<script lang="ts">
	import { onMount } from 'svelte';

	let loaded = $state(false);
	let scrollY = $state(0);

	onMount(() => {
		loaded = true;

		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						entry.target.classList.add('visible');
					}
				});
			},
			{ threshold: 0.1 }
		);

		document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));

		return () => observer.disconnect();
	});
</script>

<svelte:window bind:scrollY />

<!-- NAV -->
<nav class:scrolled={scrollY > 50}>
	<div class="nav-inner">
		<a href="#hero" class="nav-logo">
			<span class="star">✦</span> MANIA
		</a>
		<div class="nav-links">
			<a href="#manifesto">MANIFIESTO</a>
			<a href="#servicios">SERVICIOS</a>
			<a href="#portafolio">TRABAJO</a>
			<a href="#contacto">CONTACTO</a>
		</div>
	</div>
</nav>

<!-- HERO -->
<section id="hero" class="hero" class:loaded>
	<div class="hero-noise"></div>
	<div class="hero-glow"></div>

	<div class="hero-content">
		<div class="star-logo" style="transform: rotate({scrollY * 0.05}deg)">✦</div>
		<h1>
			<span class="hero-mania">MANIA</span>
			<span class="hero-divider">|</span>
			<span class="hero-studio">STUDIO</span>
		</h1>
		<p class="hero-tagline">DISEÑO CON FUEGO — CHILE, ESTD. 2026</p>
	</div>

	<div class="scroll-indicator">
		<span>SCROLL</span>
		<div class="scroll-line"></div>
	</div>
</section>

<!-- MANIFESTO -->
<section id="manifesto" class="manifesto">
	<div class="section-container">
		<div class="section-label reveal">
			<span class="star-sm">✦</span> MANIFIESTO
		</div>

		<div class="manifesto-grid">
			<div class="manifesto-text reveal">
				<h2>DISEÑAMOS EN<br />LA <span class="highlight">MADRUGADA</span></h2>
				<p>
					No somos un estudio más. Somos la obsesión por el detalle que no te deja
					dormir. Cada pixel, cada trazo, cada decisión tiene un propósito.
					Creamos identidades que arden y diseños que dejan marca.
				</p>
			</div>

			<div class="manifesto-stats reveal">
				<div class="stat">
					<span class="stat-number">∞</span>
					<span class="stat-label">HORAS DE OBSESIÓN</span>
				</div>
				<div class="stat">
					<span class="stat-number">0%</span>
					<span class="stat-label">GENÉRICO</span>
				</div>
				<div class="stat">
					<span class="stat-number">100%</span>
					<span class="stat-label">MANIA</span>
				</div>
			</div>
		</div>
	</div>
</section>

<!-- SERVICIOS -->
<section id="servicios" class="servicios">
	<div class="section-container">
		<div class="section-label reveal">
			<span class="star-sm">✦</span> SERVICIOS
		</div>

		<div class="services-grid">
			{#each [
				{ num: '01', title: 'BRANDING', desc: 'Identidades visuales que queman. Logo, paleta, tipografía, sistema visual completo.' },
				{ num: '02', title: 'DISEÑO GRÁFICO', desc: 'Piezas que gritan. Editorial, packaging, ilustración, todo lo que necesite fuego.' },
				{ num: '03', title: 'SOCIAL MEDIA', desc: 'Contenido que corta el scroll. Estrategia visual para redes que no pasa desapercibida.' },
				{ num: '04', title: 'WEB', desc: 'Sitios que se sienten. Diseño y desarrollo de experiencias digitales con personalidad.' }
			] as service, i}
				<div class="service-card reveal" style="animation-delay: {i * 0.1}s">
					<span class="service-num">{service.num}</span>
					<h3>{service.title}</h3>
					<p>{service.desc}</p>
					<div class="service-line"></div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- PORTAFOLIO -->
<section id="portafolio" class="portafolio">
	<div class="section-container">
		<div class="section-label reveal">
			<span class="star-sm">✦</span> TRABAJO SELECCIONADO
		</div>

		<div class="portfolio-grid">
			{#each [
				{ title: 'PROYECTO IGNICIÓN', cat: 'BRANDING' },
				{ title: 'CENIZA VISUAL', cat: 'DISEÑO GRÁFICO' },
				{ title: 'LLAMA DIGITAL', cat: 'WEB + SOCIAL' },
				{ title: 'CHISPA REBELDE', cat: 'BRANDING + WEB' },
				{ title: 'FUEGO INTERIOR', cat: 'EDITORIAL' },
				{ title: 'VOLCÁN CREATIVO', cat: 'SOCIAL MEDIA' }
			] as project, i}
				<div class="portfolio-item reveal" style="animation-delay: {i * 0.08}s">
					<div class="portfolio-img">
						<span class="portfolio-star">✦</span>
						<span class="portfolio-coming">PRÓXIMAMENTE</span>
					</div>
					<div class="portfolio-info">
						<h4>{project.title}</h4>
						<span class="portfolio-cat">{project.cat}</span>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<!-- MARQUEE -->
<div class="marquee">
	<div class="marquee-track">
		{#each Array(10) as _}
			<span>MANIA STUDIO <span class="star-sm">✦</span> DISEÑO CON FUEGO <span class="star-sm">✦</span> CHILE 2026 <span class="star-sm">✦</span> </span>
		{/each}
	</div>
</div>

<!-- CONTACTO -->
<footer id="contacto" class="contacto">
	<div class="section-container">
		<div class="footer-grid">
			<div class="footer-main reveal">
				<div class="footer-star">✦</div>
				<h2>¿TIENES UN<br />PROYECTO EN<br /><span class="highlight">MENTE?</span></h2>
				<a href="mailto:contacto@maniastudio.cl" class="cta-link">CONTACTO@MANIASTUDIO.CL</a>
			</div>

			<div class="footer-links reveal">
				<div class="footer-col">
					<h5>REDES</h5>
					<a href="https://www.instagram.com/maniastudio.cl/" target="_blank" rel="noopener">INSTAGRAM</a>
					<span class="footer-link-placeholder">BEHANCE</span>
					<span class="footer-link-placeholder">LINKEDIN</span>
				</div>
				<div class="footer-col">
					<h5>ESTUDIO</h5>
					<span>CHILE</span>
					<span>ESTD. 2026</span>
					<span>MANIA | STUDIO</span>
				</div>
			</div>
		</div>

		<div class="footer-bottom reveal">
			<span>&copy; 2026 MANIA STUDIO. TODOS LOS DERECHOS RESERVADOS.</span>
			<span class="footer-made">HECHO CON <span class="star-sm">✦</span> Y FUEGO</span>
		</div>
	</div>
</footer>

<style>
	/* ===================== NAV ===================== */
	nav {
		position: fixed;
		top: 0;
		left: 0;
		width: 100%;
		z-index: 100;
		padding: 1.5rem 2rem;
		transition: all 0.4s ease;
	}

	nav.scrolled {
		background: rgba(10, 10, 10, 0.9);
		backdrop-filter: blur(20px);
		padding: 1rem 2rem;
		border-bottom: 1px solid var(--grey);
	}

	.nav-inner {
		max-width: 1400px;
		margin: 0 auto;
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.nav-logo {
		font-family: var(--font-display);
		font-size: 1.5rem;
		letter-spacing: 0.1em;
		color: var(--text) !important;
	}

	.nav-logo .star {
		color: var(--yellow);
		font-size: 1.2rem;
	}

	.nav-links {
		display: flex;
		gap: 2.5rem;
	}

	.nav-links a {
		font-family: var(--font-body);
		font-size: 0.7rem;
		letter-spacing: 0.15em;
		color: var(--text-dim) !important;
		transition: color 0.3s;
	}

	.nav-links a:hover {
		color: var(--yellow) !important;
		opacity: 1;
	}

	/* ===================== HERO ===================== */
	.hero {
		position: relative;
		height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		overflow: hidden;
		background: var(--black);
	}

	.hero-noise {
		position: absolute;
		inset: 0;
		opacity: 0.04;
		background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
		background-size: 256px;
	}

	.hero-glow {
		position: absolute;
		width: 600px;
		height: 600px;
		border-radius: 50%;
		background: radial-gradient(circle, var(--fire-orange) 0%, var(--fire-red) 30%, transparent 70%);
		opacity: 0.15;
		filter: blur(80px);
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		animation: pulse-glow 4s ease-in-out infinite;
	}

	@keyframes pulse-glow {
		0%, 100% { opacity: 0.1; transform: translate(-50%, -50%) scale(1); }
		50% { opacity: 0.2; transform: translate(-50%, -50%) scale(1.1); }
	}

	.hero-content {
		text-align: center;
		z-index: 1;
		opacity: 0;
		transform: translateY(30px);
		transition: all 1s cubic-bezier(0.16, 1, 0.3, 1);
	}

	.hero.loaded .hero-content {
		opacity: 1;
		transform: translateY(0);
	}

	.star-logo {
		font-size: 5rem;
		color: var(--yellow);
		margin-bottom: 1.5rem;
		filter: drop-shadow(0 0 40px var(--yellow-dim));
		transition: transform 0.1s linear;
	}

	h1 {
		font-family: var(--font-display);
		font-size: clamp(4rem, 12vw, 10rem);
		letter-spacing: 0.05em;
		line-height: 0.9;
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.3em;
	}

	.hero-mania {
		color: var(--text);
	}

	.hero-divider {
		color: var(--yellow);
		font-weight: 100;
		opacity: 0.5;
	}

	.hero-studio {
		color: var(--text);
	}

	.hero-tagline {
		font-family: var(--font-body);
		font-size: 0.75rem;
		letter-spacing: 0.4em;
		color: var(--text-dim);
		margin-top: 2rem;
	}

	.scroll-indicator {
		position: absolute;
		bottom: 2rem;
		left: 50%;
		transform: translateX(-50%);
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.5rem;
		z-index: 1;
		opacity: 0;
		animation: fade-in 1s 1.5s forwards;
	}

	.scroll-indicator span {
		font-size: 0.6rem;
		letter-spacing: 0.3em;
		color: var(--text-dim);
	}

	.scroll-line {
		width: 1px;
		height: 40px;
		background: var(--yellow);
		animation: scroll-pulse 2s ease-in-out infinite;
	}

	@keyframes scroll-pulse {
		0%, 100% { opacity: 0.3; transform: scaleY(0.5); }
		50% { opacity: 1; transform: scaleY(1); }
	}

	@keyframes fade-in {
		to { opacity: 1; }
	}

	/* ===================== SECTIONS COMMON ===================== */
	.section-container {
		max-width: 1400px;
		margin: 0 auto;
		padding: 0 2rem;
	}

	.section-label {
		font-family: var(--font-body);
		font-size: 0.7rem;
		letter-spacing: 0.3em;
		color: var(--text-dim);
		margin-bottom: 4rem;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.star-sm {
		color: var(--yellow);
		font-size: 0.8em;
	}

	.highlight {
		color: var(--yellow);
	}

	/* Reveal animation */
	.reveal {
		opacity: 0;
		transform: translateY(40px);
		transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
	}

	:global(.reveal.visible) {
		opacity: 1;
		transform: translateY(0);
	}

	/* ===================== MANIFESTO ===================== */
	.manifesto {
		padding: 10rem 0;
		background: var(--dark);
		border-top: 1px solid var(--grey);
		border-bottom: 1px solid var(--grey);
	}

	.manifesto-grid {
		display: grid;
		grid-template-columns: 1.5fr 1fr;
		gap: 6rem;
		align-items: start;
	}

	.manifesto-text h2 {
		font-family: var(--font-display);
		font-size: clamp(2.5rem, 5vw, 4.5rem);
		letter-spacing: 0.03em;
		line-height: 1;
		margin-bottom: 2rem;
	}

	.manifesto-text p {
		font-size: 0.85rem;
		line-height: 1.8;
		color: var(--text-dim);
		max-width: 500px;
	}

	.manifesto-stats {
		display: flex;
		flex-direction: column;
		gap: 2.5rem;
		padding-top: 1rem;
	}

	.stat {
		display: flex;
		flex-direction: column;
		gap: 0.3rem;
		padding-bottom: 2rem;
		border-bottom: 1px solid var(--grey);
	}

	.stat-number {
		font-family: var(--font-display);
		font-size: 3rem;
		color: var(--yellow);
		line-height: 1;
	}

	.stat-label {
		font-size: 0.65rem;
		letter-spacing: 0.2em;
		color: var(--text-dim);
	}

	/* ===================== SERVICIOS ===================== */
	.servicios {
		padding: 10rem 0;
	}

	.services-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 1px;
		background: var(--grey);
	}

	.service-card {
		background: var(--black);
		padding: 3rem;
		position: relative;
		transition: background 0.4s;
	}

	.service-card:hover {
		background: var(--dark);
	}

	.service-card:hover .service-num {
		color: var(--yellow);
	}

	.service-card:hover .service-line {
		width: 100%;
		background: var(--yellow);
	}

	.service-num {
		font-family: var(--font-display);
		font-size: 1.2rem;
		color: var(--text-dim);
		transition: color 0.4s;
		display: block;
		margin-bottom: 1.5rem;
	}

	.service-card h3 {
		font-family: var(--font-display);
		font-size: clamp(1.8rem, 3vw, 2.5rem);
		letter-spacing: 0.05em;
		margin-bottom: 1rem;
	}

	.service-card p {
		font-size: 0.75rem;
		line-height: 1.7;
		color: var(--text-dim);
		max-width: 350px;
	}

	.service-line {
		position: absolute;
		bottom: 0;
		left: 0;
		height: 2px;
		width: 0;
		background: var(--fire-orange);
		transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);
	}

	/* ===================== PORTAFOLIO ===================== */
	.portafolio {
		padding: 10rem 0;
		background: var(--dark);
		border-top: 1px solid var(--grey);
	}

	.portfolio-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1.5rem;
	}

	.portfolio-item {
		cursor: pointer;
	}

	.portfolio-img {
		aspect-ratio: 4/5;
		background: var(--grey);
		position: relative;
		overflow: hidden;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 1rem;
		transition: all 0.4s;
		border: 1px solid transparent;
	}

	.portfolio-item:hover .portfolio-img {
		border-color: var(--yellow);
		background: var(--dark-card);
	}

	.portfolio-item:hover .portfolio-star {
		transform: rotate(90deg) scale(1.2);
		color: var(--yellow);
	}

	.portfolio-star {
		font-size: 3rem;
		color: var(--text-dim);
		transition: all 0.5s cubic-bezier(0.16, 1, 0.3, 1);
	}

	.portfolio-coming {
		font-size: 0.6rem;
		letter-spacing: 0.3em;
		color: var(--text-dim);
	}

	.portfolio-info {
		padding: 1rem 0;
	}

	.portfolio-info h4 {
		font-family: var(--font-display);
		font-size: 1.2rem;
		letter-spacing: 0.05em;
		margin-bottom: 0.3rem;
	}

	.portfolio-cat {
		font-size: 0.6rem;
		letter-spacing: 0.2em;
		color: var(--text-dim);
	}

	/* ===================== MARQUEE ===================== */
	.marquee {
		overflow: hidden;
		padding: 1.5rem 0;
		background: var(--yellow);
		white-space: nowrap;
	}

	.marquee-track {
		display: inline-flex;
		animation: marquee 30s linear infinite;
	}

	.marquee-track span {
		font-family: var(--font-display);
		font-size: 1.3rem;
		letter-spacing: 0.1em;
		color: var(--black);
		padding: 0 1rem;
	}

	.marquee-track .star-sm {
		color: var(--fire-red);
	}

	@keyframes marquee {
		to { transform: translateX(-50%); }
	}

	/* ===================== CONTACTO / FOOTER ===================== */
	.contacto {
		padding: 10rem 0 3rem;
		background: var(--black);
		border-top: 1px solid var(--grey);
	}

	.footer-grid {
		display: grid;
		grid-template-columns: 1.5fr 1fr;
		gap: 4rem;
		margin-bottom: 8rem;
	}

	.footer-star {
		font-size: 3rem;
		color: var(--yellow);
		margin-bottom: 2rem;
		filter: drop-shadow(0 0 30px var(--yellow-dim));
	}

	.footer-main h2 {
		font-family: var(--font-display);
		font-size: clamp(3rem, 6vw, 5rem);
		letter-spacing: 0.03em;
		line-height: 1;
		margin-bottom: 2.5rem;
	}

	.cta-link {
		font-family: var(--font-display);
		font-size: clamp(1.2rem, 2.5vw, 2rem);
		letter-spacing: 0.1em;
		color: var(--yellow) !important;
		border-bottom: 2px solid var(--yellow);
		padding-bottom: 0.3rem;
		transition: all 0.3s;
	}

	.cta-link:hover {
		opacity: 1 !important;
		filter: drop-shadow(0 0 20px var(--yellow-dim));
	}

	.footer-links {
		display: flex;
		gap: 4rem;
		padding-top: 1rem;
	}

	.footer-col {
		display: flex;
		flex-direction: column;
		gap: 0.8rem;
	}

	.footer-col h5 {
		font-family: var(--font-body);
		font-size: 0.65rem;
		letter-spacing: 0.25em;
		color: var(--text-dim);
		margin-bottom: 0.5rem;
	}

	.footer-col a, .footer-col span {
		font-size: 0.75rem;
		color: var(--text-dim);
		letter-spacing: 0.05em;
	}

	.footer-col a:hover {
		color: var(--yellow);
	}

	.footer-bottom {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding-top: 2rem;
		border-top: 1px solid var(--grey);
		font-size: 0.6rem;
		letter-spacing: 0.15em;
		color: var(--text-dim);
	}

	.footer-made .star-sm {
		color: var(--yellow);
	}

	/* ===================== RESPONSIVE ===================== */
	@media (max-width: 900px) {
		.nav-links {
			display: none;
		}

		h1 {
			flex-direction: column;
			gap: 0.1em;
		}

		.hero-divider {
			display: none;
		}

		.manifesto-grid {
			grid-template-columns: 1fr;
			gap: 4rem;
		}

		.services-grid {
			grid-template-columns: 1fr;
		}

		.portfolio-grid {
			grid-template-columns: repeat(2, 1fr);
			gap: 1rem;
		}

		.footer-grid {
			grid-template-columns: 1fr;
			gap: 4rem;
		}

		.footer-bottom {
			flex-direction: column;
			gap: 1rem;
			text-align: center;
		}
	}

	@media (max-width: 500px) {
		.portfolio-grid {
			grid-template-columns: 1fr;
		}

		.star-logo {
			font-size: 3rem;
		}
	}
</style>
