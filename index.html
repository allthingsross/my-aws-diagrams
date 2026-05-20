<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AWS Topology Diagram</title>
    <style>
        :root {
            --vpc-bg: #f1f5f9;
            --vpc-border: #0ea5e9;
            --subnet-pub-bg: #f0fdf4;
            --subnet-pub-border: #22c55e;
            --subnet-priv-bg: #fff7ed;
            --subnet-priv-border: #f97316;
            --card-bg: #ffffff;
            --text-main: #1e293b;
            --text-muted: #64748b;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background-color: #f8fafc;
            color: var(--text-main);
            margin: 0;
            padding: 15px;
        }
        .vpc-container {
            width: 100%;
            background-color: var(--vpc-bg);
            border: 2px dashed var(--vpc-border);
            border-radius: 8px;
            padding: 15px;
            box-sizing: border-box;
        }
        .vpc-header {
            font-weight: bold;
            color: var(--vpc-border);
            margin-bottom: 15px;
        }
        .topology-flow {
            display: flex;
            flex-direction: column;
            gap: 15px;
            align-items: center;
        }
        .subnet {
            width: 100%;
            border-radius: 6px;
            padding: 15px;
            box-sizing: border-box;
        }
        .subnet-header {
            font-size: 0.9rem;
            font-weight: bold;
            margin-bottom: 10px;
        }
        .public-subnet {
            background-color: var(--subnet-pub-bg);
            border: 2px solid var(--subnet-pub-border);
        }
        .public-subnet .subnet-header { color: var(--subnet-pub-border); }
        .private-subnet {
            background-color: var(--subnet-priv-bg);
            border: 2px solid var(--subnet-priv-border);
        }
        .private-subnet .subnet-header { color: var(--subnet-priv-border); }
        .component-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 10px;
            width: 100%;
        }
        .node-card {
            background: var(--card-bg);
            border: 1px solid #e2e8f0;
            border-radius: 6px;
            padding: 12px;
            text-align: center;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
        }
        .node-title { font-weight: bold; font-size: 0.9rem; margin: 0; }
        .node-desc { font-size: 0.75rem; color: var(--text-muted); margin: 4px 0 0 0; }
        .arrow { text-align: center; color: var(--text-muted); font-size: 20px; }
    </style>
</head>
<body>

    <div class="vpc-container">
        <div class="vpc-header">🌐 AWS VPC (10.0.0.0/16)</div>
        <div class="topology-flow">
            
            <!-- Public Subnet -->
            <div class="subnet public-subnet">
                <div class="subnet-header">Public Subnet (Tier 1)</div>
                <div class="component-grid">
                    <div class="node-card">
                        <p class="node-title">Load Balancer</p>
                        <p class="node-desc">alb-public-main</p>
                    </div>
                </div>
            </div>

            <div class="arrow">↓</div>

            <!-- Private App Subnet -->
            <div class="subnet private-subnet">
                <div class="subnet-header">Private App Subnet (Tier 2)</div>
                <div class="component-grid">
                    <div class="node-card">
                        <p class="node-title">App Instance A</p>
                        <p class="node-desc">ec2-us-east-1a</p>
                    </div>
                    <div class="node-card">
                        <p class="node-title">App Instance B</p>
                        <p class="node-desc">ec2-us-east-1b</p>
                    </div>
                </div>
            </div>

            <div class="arrow">↓</div>

            <!-- Private Database Subnet -->
            <div class="subnet private-subnet" style="--subnet-priv-border: #3b82f6; --subnet-priv-bg: #eff6ff;">
                <div class="subnet-header" style="color: #3b82f6;">Database Subnet (Tier 3)</div>
                <div class="component-grid">
                    <div class="node-card">
                        <p class="node-title">Amazon RDS</p>
                        <p class="node-desc">PostgreSQL (Primary)</p>
                    </div>
                </div>
            </div>

        </div>
    </div>

</body>
</html>
