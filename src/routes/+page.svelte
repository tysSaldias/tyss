<script lang="ts">
	import Hero from '$lib/components/home/Hero.svelte';
	import DespachoBanner from '$lib/components/home/DespachoBanner.svelte';
	import FeaturedProducts from '$lib/components/home/FeaturedProducts.svelte';
	import InstagramEmbed from '$lib/components/home/InstagramEmbed.svelte';
	import Testimonios from '$lib/components/home/Testimonios.svelte';
	import SucursalAliada from '$lib/components/home/SucursalAliada.svelte';
	import CtaWhatsApp from '$lib/components/home/CtaWhatsApp.svelte';
</script>

<svelte:head>
	<title>Timbres y Sellos Saldias | Timbres y Sellos Personalizados en Quilpué</title>
	<meta name="description" content="Timbres personalizados, sellos 3D y fechadores importados en Quilpué, Villa Alemana, Belloto y Peña Blanca. Calidad artesanal para tu negocio. ¡Cotiza por WhatsApp!" />
	<meta property="og:title" content="Timbres y Sellos Saldias | Timbres y Sellos Personalizados" />
	<meta property="og:description" content="Timbres personalizados, sellos 3D y fechadores importados en Quilpué, Villa Alemana, Belloto y Peña Blanca." />
	<meta property="og:url" content="https://timbresysellossaldias.cl" />
</svelte:head>

<Hero />
<DespachoBanner />
<FeaturedProducts />
<InstagramEmbed />
<Testimonios />
<section id="estilomania" class="mx-auto max-w-5xl px-4 py-16 sm:px-6">
	<SucursalAliada />
</section>
<CtaWhatsApp />
