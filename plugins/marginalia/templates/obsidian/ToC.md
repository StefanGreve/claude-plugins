>[!SUMMARY] Table of Contents
>
<%*

    let lines = (await tp.file.content).split('\n');

    // marginalia vaults hold index files of the same name in every repository folder, so links carry the vault-relative path, not the bare title
    let path = tp.file.path(true).replace(/\.md$/, '');

    let fence = false;

    let headers = [];

    for (let line of lines) {

        // toggle fenced code blocks so comments like '# foo' are not picked up as headers
        if (line.match(/^\s*(```|~~~)/)) { fence = !fence; continue; }

        if (fence) continue;

        // the H1 is the title, so the table starts at h2 and stops at h3
        let match = line.match(/^(#{2,3})\s+(\S.*?)\s*$/);

        if (!match) continue;

        // get header text without special characters like '[' and ']'
        headers.push({ level: match[1].length, text: match[2].replace(/[\[\]]+/g, '') });

    }

    // indent relative to the shallowest header level (usually h2)
    let min = Math.min(...headers.map(h => h.level));

    // prepend block-quote (>), indentation and bullet-point (-)
    tR += headers

        .map(h => `> ${'    '.repeat(h.level - min)}- [[${path}#${h.text}|${h.text}]]`)

        .join('\n');

%>
