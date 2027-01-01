<script lang="ts">
	import Landing from "#lib/components/Landing.svelte";

	const stored = "https://old-shop.test/logo.png";
	const edited = "https://shop.example.com/logo.png";

	const steps = [
		{
			title: "What PHP stored",
			length: stored.length,
			text: stored,
			note: `${stored.length} is the length of the text.`,
		},
		{
			title: "Changed by hand",
			length: stored.length,
			text: edited,
			note: `The text is ${edited.length} long now, so PHP refuses to read it.`,
			highlight: "bg-error/15 text-error",
		},
		{
			title: "Changed in Serialize",
			length: edited.length,
			text: edited,
			note: "The number is updated for you, and PHP reads it fine.",
			highlight: "bg-success/15 text-success",
		},
	];

	const facts = [
		{
			title: "See what's in there",
			text: "Paste it in and get a tree you can read. Change values and types, or add and delete entries.",
		},
		{ title: "To JSON, and back", text: "Class names, private properties, references and enums all survive the trip." },
		{
			title: "Safe with customer data",
			text: "Everything runs in your browser. What you paste isn't uploaded or stored.",
		},
	];
</script>

<svelte:head>
	<title>serialize · Edit PHP serialized data</title>
	<meta
		name="description"
		content="Parse, edit and convert PHP serialized data and JSON. Everything runs in your browser."
	/>
</svelte:head>

<Landing
	name="Serialize"
	title="Edit PHP serialized data without breaking it."
	open={{ href: "/editor", label: "Open the editor" }}
	repo="https://github.com/almeidx/serialize"
	license="AGPL-3.0"
>
	{#snippet lede()}
		PHP writes the length of every string next to it. Change one without the other and PHP can't read it. Serialize
		keeps them in step.
	{/snippet}

	<ol class="mt-12 divide-y divide-border rounded-lg border border-border">
		{#each steps as { title, length, text, note, highlight } (title)}
			<li class="p-4 sm:p-5">
				<h2 class="font-semibold">{title}</h2>
				<p class="mt-2 font-mono wrap-anywhere sm:text-xl">
					<span class="text-muted">s:</span><b class={["rounded px-1", highlight]}>{length}</b><span class="text-muted">
						:"
					</span>{text}<span class="text-muted">";</span>
				</p>
				<p class="mt-2 text-muted">{note}</p>
			</li>
		{/each}
	</ol>

	<dl class="mt-12 grid gap-x-10 gap-y-6 sm:grid-cols-3">
		{#each facts as { title, text } (title)}
			<div>
				<dt class="font-semibold">{title}</dt>
				<dd class="mt-1 text-pretty text-muted">{text}</dd>
			</div>
		{/each}
	</dl>
</Landing>
