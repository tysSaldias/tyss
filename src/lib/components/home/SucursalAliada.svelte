<script lang="ts">
	// EstiloMania es una tienda aliada: no es parte de Timbres y Sellos Saldías.
	// Vende nuestros productos en su local, así que la tarjeta tiene que dejar
	// claro de quién es cada cosa — de ahí la etiqueta y la línea aclaratoria.
	const logo = {
		src: '/assets/aliados/estilomania.webp',
		alt: 'EstiloMania, Uniformes corporativos'
	};
</script>

<!-- La tarjeta del aliado. No trae <section> ni márgenes propios a propósito:
     la home la envuelve en su sección y /contacto la usa dentro del bloque de
     ubicación, donde la tarjeta tiene que alinearse con las de al lado. -->
<div
	class="flex flex-col items-center gap-8 rounded-2xl border border-brand-border bg-brand-card p-8 text-center sm:p-10 md:flex-row md:gap-10 md:text-left"
>
	<div class="shrink-0">
		<img
			src={logo.src}
			alt={logo.alt}
			width="220"
			height="220"
			loading="lazy"
			decoding="async"
			class="h-40 w-40 rounded-full object-contain sm:h-48 sm:w-48"
		/>
	</div>

	<div>
		<p
			class="mb-3 inline-flex items-center gap-2 rounded-full border border-brand-yellow/40 px-3 py-1 text-xs font-semibold tracking-wide text-brand-yellow uppercase"
		>
			Tienda aliada
		</p>

		<h2 class="text-2xl font-bold text-white sm:text-3xl">
			Donde puedes encontrar nuestros productos
		</h2>

		<p class="mt-3 text-base leading-relaxed text-gray-300 sm:text-lg">
			Puedes encontrar nuestros productos en <strong class="text-white">EstiloMania</strong>,
			Uniformes corporativos
		</p>

		<p class="mt-4 text-sm leading-relaxed text-gray-500">
			EstiloMania es una tienda aliada, no es parte de Timbres y Sellos Saldías. Los productos
			que ves acá son nuestros; la atención y las compras en su local son de ellos.
		</p>
	</div>
</div>
