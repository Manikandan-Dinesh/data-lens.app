import { createFileRoute } from "@tanstack/react-router";
import { useState } from "react";

import { Dashboard } from "@/components/Dashboard";
import { Landing } from "@/components/Landing";
import type { Dataset } from "@/lib/analyze";

const title = "DataLens — Turn any data file into clear charts";
const description =
  "Upload any CSV, Excel or JSON file and DataLens shows what is inside: charts, totals, averages and key findings. Your file stays on your device.";

// The home route ships no og:image, so serve-time hosting can inject the
// project's social preview (explicit og:image or latest screenshot).
export const Route = createFileRoute("/")({
  head: () => ({
    meta: [
      { title },
      { name: "description", content: description },
      { property: "og:title", content: title },
      { property: "og:description", content: description },
      { property: "og:type", content: "website" },
      { name: "twitter:card", content: "summary_large_image" },
    ],
  }),
  component: Index,
});

function Index() {
  const [dataset, setDataset] = useState<Dataset | null>(null);
  if (!dataset) return <Landing onLoad={setDataset} />;
  return <Dashboard dataset={dataset} onReset={() => setDataset(null)} />;
}
