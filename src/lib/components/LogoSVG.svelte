<script lang="ts">
	import Microbe from './Microbe.svelte';

	let cornerRadius = $state(12);
	let stroke = $state('#ff00ff');
	let strokeRadius = $state(4);
	let fill = $state('#0000');
	let gutterSize = $state(20);
	let gapSize = $state(50);
	let width = $state(600);
	let height = $state(300);
	let gapAnchor = $state(0.5);
	let unit = $derived((width - gutterSize * 3) / 9);
</script>

<div
	id="logo-wrapper"
	style:--gutterSize={gutterSize + 'px'}
	style:--width={width + 'px'}
	style:--height={height + 'px'}
>
    <svg id="n" height="100%" viewBox={`0 0 ${unit * 3} ${height}`} preserveAspectRatio="none">
		<mask mask-type="luminance" id="n-mask">
			<rect ry={cornerRadius} width="100%" height="100%" fill="white"></rect>
   
			<line
				x2="66.6666%"
				x1="66.6666%"
				y1={0}
				y2={height - (gapSize + gutterSize / 2)}
				stroke="black"
				stroke-width={gutterSize - strokeRadius}
				stroke-linecap="round"
			></line>
			<line
				x2="33.3333%"
				x1="33.333%"
				y1={gapSize + gutterSize / 2}
				y2="100%"
				stroke="black"
				stroke-width={gutterSize - strokeRadius}
				stroke-linecap="round"
			></line>
		</mask>
		<g mask="url(#n-mask)">
			<rect
				ry={cornerRadius}
				width="100%"
				height="100%"
				{fill}
				{stroke}
				stroke-width={strokeRadius * 2}
			></rect>
   
			<line
			x2="66.6666%"
			x1="66.6666%"
				y1={0}
				y2={height - (gapSize + gutterSize / 2)}
				{stroke}
				stroke-width={gutterSize + strokeRadius}
				stroke-linecap="round"
			></line>
			<line
			x2="33.3333%"
			x1="33.333%"
				y1={gapSize + gutterSize / 2}
				y2="100%"
				{stroke}
				stroke-width={gutterSize + strokeRadius}
				stroke-linecap="round"
			></line>
		</g>
	</svg>
	<svg id="o" height="100%" viewBox={`0 0 ${unit * 2} ${height}`} preserveAspectRatio="none">
		<mask id="o-mask" mask-type="luminance">
			<rect ry={cornerRadius} width="100%" height="100%" fill="white"></rect>

			<line
				x2="50%"
				x1="50%"
				y1={gapSize + gutterSize / 2}
				y2={height - gapSize - gutterSize / 2}
				stroke="black"
				stroke-width={gutterSize - strokeRadius}
				stroke-linecap="round"
			></line>
		</mask>
		<g mask="url(#o-mask)">
			<rect
				ry={cornerRadius}
				width="100%"
				height="100%"
				{fill}
				{stroke}
				stroke-width={strokeRadius * 2}
			></rect>
			<line
				x2="50%"
				x1="50%"
				y1={gapSize + gutterSize / 2}
				y2={height - gapSize - gutterSize / 2}
				{stroke}
				stroke-width={gutterSize + strokeRadius}
				stroke-linecap="round"
			></line>
		</g>
	</svg>
	<svg id="a" height="100%" viewBox={`0 0 ${unit * 2} ${height}`} preserveAspectRatio="none">
		<mask id="a-mask">
			<rect ry={cornerRadius} width="100%" height="100%" fill="white"></rect>

			<line
				x2="50%"
				x1="50%"
				y1={gapSize + gutterSize / 2}
				y2={height * gapAnchor - (gapSize + gutterSize) / 2}
				stroke="black"
				stroke-width={gutterSize - strokeRadius}
				stroke-linecap="round"
			></line>
			<line
				x2="50%"
				x1="50%"
				y1={height * gapAnchor + (gapSize + gutterSize) / 2}
				y2="100%"
				stroke="black"
				stroke-width={gutterSize - strokeRadius}
				stroke-linecap="round"
			></line>
		</mask>
		<g mask="url(#a-mask)">
			<rect
				ry={cornerRadius}
				width="100%"
				height="100%"
				{fill}
				{stroke}
				stroke-width={strokeRadius * 2}
			></rect>
			<line
				x2="50%"
				x1="50%"
				y1={gapSize + gutterSize / 2}
				y2={height * gapAnchor - (gapSize + gutterSize) / 2}
				{stroke}
				stroke-width={gutterSize + strokeRadius}
				stroke-linecap="round"
			></line>
			<line
				x2="50%"
				x1="50%"
				y1={height * gapAnchor + (gapSize + gutterSize) / 2}
				y2="100%"
				{stroke}
				stroke-width={gutterSize + strokeRadius}
				stroke-linecap="round"
			></line>
		</g>
	</svg>
	<svg id="h" height="100%" viewBox={`0 0 ${unit * 2} ${height}`} preserveAspectRatio="none">
		<mask mask-type="luminance" id="h-mask">
			<rect ry={cornerRadius} width="100%" height="100%" fill="white"></rect>

			<line
				x2="50%"
				x1="50%"
				y1={0}
				y2={height * gapAnchor - (gapSize + gutterSize) / 2}
				stroke="black"
				stroke-width={gutterSize - strokeRadius}
				stroke-linecap="round"
			></line>
			<line
				x2="50%"
				x1="50%"
				y1={height * gapAnchor + (gapSize + gutterSize) / 2}
				y2="100%"
				stroke="black"
				stroke-width={gutterSize - strokeRadius}
				stroke-linecap="round"
			></line>
		</mask>
		<g mask="url(#h-mask)">
			<rect
				ry={cornerRadius}
				width="100%"
				height="100%"
				{fill}
				{stroke}
				stroke-width={strokeRadius * 2}
			></rect>

			<line
				x2="50%"
				x1="50%"
				y1={0}
				y2={height * gapAnchor - (gapSize + gutterSize) / 2}
				{stroke}
				stroke-width={gutterSize + strokeRadius}
				stroke-linecap="round"
			></line>
			<line
				x2="50%"
				x1="50%"
				y1={height * gapAnchor + (gapSize + gutterSize) / 2}
				y2="100%"
				{stroke}
				stroke-width={gutterSize + strokeRadius}
				stroke-linecap="round"
			></line>
		</g>
	</svg>
</div>
<Microbe
	controls={{
	width: { get: () => width, set: (v) => (width = v), max: 800 },
	height: { get: () => height, set: (v) => (height = v), max: 400 },
		cornerRadius: { get: () => cornerRadius, set: (v) => (cornerRadius = v) },
		gapAnchor: {
			get: () => gapAnchor,
			set: (v) => (gapAnchor = v),
			max: 1,
			step: 0.001
		},
		gapSize: {
			get: () => gapSize,
			set: (v) => (gapSize = v)
		},
		gutterSize: {
			get: () => gutterSize,
			set: (v) => {
				gutterSize = v;
			}
		}
	}}
></Microbe>

<style>
	#logo-wrapper #n {
		width: calc(3 / 9 * 100%);
		display: block;
	}
	#logo-wrapper #o,
	#logo-wrapper #a,
	#logo-wrapper #h {
		width: calc(2 / 9 * 100%);
		display: block;
	}
	#logo-wrapper {
		--width: 600px;
		--height: 40px;
		--gutterSize: 4px;
		width: var(--width);
		display: flex;
		height: var(--height);
		gap: var(--gutterSize);
	}
</style>
