<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vibhor Singhal | HR Generalist | People Experience Analyst</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f0f2f5;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 500px;
            margin-left: auto;
            margin-right: auto;
            height: 300px;
            max-height: 350px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
                max-height: 400px;
            }
        }
        .kpi-card {
            background-color: #003F5C;
            color: white;
        }
        .flow-step {
            border-color: #7A5195;
            color: #003F5C;
        }
        .flow-arrow {
            color: #7A5195;
        }
    </style>
</head>
<body class="text-gray-800">

    <div class="container mx-auto p-4 md:p-8">

        <header class="text-center mb-12">
            <h1 class="text-4xl md:text-6xl font-black text-[#003F5C] uppercase">Vibhor Singhal</h1>
            <p class="text-xl md:text-2xl font-semibold text-[#7A5195] mt-2">HR Generalist and People Operations Analyst: Driving Impact with Data</p>
        </header>

        <main class="space-y-12">

            <section class="grid grid-cols-1 md:grid-cols-3 gap-8 items-center">
                <div class="md:col-span-1 bg-white rounded-lg shadow-lg p-6 text-center">
                    <p class="text-8xl font-black text-[#FFA600]">2+</p>
                    <p class="text-2xl font-bold text-[#003F5C] mt-2">Years of Experience</p>
                    <p class="mt-4 text-gray-600">Spanning diverse industries including IT Consulting, IT Services, and Food & Beverages, delivering comprehensive HR solutions.</p>
                </div>
                <div class="md:col-span-2 bg-white rounded-lg shadow-lg p-6">
                    <h2 class="text-2xl font-bold text-center text-[#003F5C] mb-4">Core Competency Distribution</h2>
                    <p class="text-center text-gray-600 mb-6">A balanced skill set blending operational HR excellence with powerful data analytics and system proficiency to create efficient and engaging workplaces.</p>
                    <div class="chart-container">
                        <canvas id="skillsDonutChart"></canvas>
                    </div>
                </div>
            </section>

            <section class="bg-white rounded-lg shadow-lg p-6">
                <h2 class="text-2xl font-bold text-center text-[#003F5C] mb-4">Quantifiable Business Impact</h2>
                <p class="text-center text-gray-600 mb-8 max-w-3xl mx-auto">By implementing data-driven strategies and optimizing processes, I have consistently delivered measurable improvements in key HR performance indicators.</p>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div class="kpi-card rounded-lg p-6 text-center shadow-xl">
                        <p class="text-5xl font-extrabold text-[#FFA600]">10%</p>
                        <p class="text-xl font-semibold mt-2">Boost in Employee Engagement</p>
                    </div>
                    <div class="kpi-card rounded-lg p-6 text-center shadow-xl">
                        <p class="text-5xl font-extrabold text-[#FFA600]">15%</p>
                        <p class="text-xl font-semibold mt-2">Faster HR Workflows</p>
                    </div>
                    <div class="kpi-card rounded-lg p-6 text-center shadow-xl">
                        <p class="text-5xl font-extrabold text-[#FFA600]">20%</p>
                        <p class="text-xl font-semibold mt-2">Reduction in Time-to-Hire</p>
                    </div>
                </div>
                <div class="mt-8 chart-container mx-auto">
                    <canvas id="impactBarChart"></canvas>
                </div>
            </section>

            <section>
                <h2 class="text-2xl font-bold text-center text-[#003F5C] mb-6">End-to-End HR Lifecycle Expertise</h2>
                <p class="text-center text-gray-600 mb-8 max-w-3xl mx-auto">My experience covers every stage of the employee journey, ensuring a seamless and positive experience from initial contact to offboarding.</p>
                <div class="flex flex-col md:flex-row justify-center items-center gap-4 md:gap-0">
                    <div class="flow-step border-4 rounded-lg p-4 font-bold text-center w-48">Talent Acquisition</div>
                    <div class="flow-arrow text-4xl font-light transform md:-rotate-0 rotate-90">→</div>
                    <div class="flow-step border-4 rounded-lg p-4 font-bold text-center w-48">Onboarding</div>
                    <div class="flow-arrow text-4xl font-light transform md:-rotate-0 rotate-90">→</div>
                    <div class="flow-step border-4 rounded-lg p-4 font-bold text-center w-48">Engagement & Ops</div>
                    <div class="flow-arrow text-4xl font-light transform md:-rotate-0 rotate-90">→</div>
                    <div class="flow-step border-4 rounded-lg p-4 font-bold text-center w-48">Payroll</div>
                    <div class="flow-arrow text-4xl font-light transform md:-rotate-0 rotate-90">→</div>
                    <div class="flow-step border-4 rounded-lg p-4 font-bold text-center w-48">Offboarding</div>
                </div>
            </section>

            <section class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div class="bg-white rounded-lg shadow-lg p-6">
                    <h2 class="text-2xl font-bold text-center text-[#003F5C] mb-4">HRIS & Tool Proficiency</h2>
                    <p class="text-center text-gray-600 mb-6">Hands-on experience with a wide array of industry-leading HRMS and data analysis tools to manage and interpret workforce data effectively.</p>
                    <ul class="grid grid-cols-2 gap-4 text-center">
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ SAP</li>
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ ZOHO</li>
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ Oracle HCM</li>
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ Workday</li>
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ Python</li>
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ Tableau</li>
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ RStudio</li>
                        <li class="bg-gray-100 p-3 rounded-md font-semibold">✓ Advanced Excel</li>
                    </ul>
                </div>
                <div class="bg-white rounded-lg shadow-lg p-6 flex flex-col justify-center items-center">
                    <h2 class="text-2xl font-bold text-center text-[#003F5C] mb-4">The Analytics Edge</h2>
                    <p class="text-center text-gray-600 mb-6">Leveraged Python to build a predictive salary model, demonstrating a commitment to data-driven decision-making in HR.</p>
                    <div class="text-center">
                        <p class="text-7xl font-black text-[#EF5675]">85%</p>
                        <p class="text-xl font-bold text-[#003F5C] mt-2">Predictive Model Accuracy</p>
                    </div>
                </div>
            </section>

        </main>

        <footer class="text-center mt-12 pt-8 border-t border-gray-300">
            <p class="text-xl font-bold text-[#003F5C]">Let's Connect</p>
            <p class="text-gray-600 mt-2">vibhor.singhal1999@gmail.com | +91-7725961948</p>
        </footer>
    </div>

    <script>
        const tooltipTitleCallback = (tooltipItems) => {
            const item = tooltipItems[0];
            let label = item.chart.data.labels[item.dataIndex];
            if (Array.isArray(label)) {
                return label.join(' ');
            }
            return label;
        };

        const wrapLabel = (label, maxLength = 16) => {
            if (label.length <= maxLength) {
                return label;
            }
            const words = label.split(' ');
            const lines = [];
            let currentLine = '';
            for (const word of words) {
                if ((currentLine + word).length > maxLength) {
                    lines.push(currentLine.trim());
                    currentLine = '';
                }
                currentLine += word + ' ';
            }
            lines.push(currentLine.trim());
            return lines;
        };

        const skillsDonutCtx = document.getElementById('skillsDonutChart').getContext('2d');
        new Chart(skillsDonutCtx, {
            type: 'doughnut',
            data: {
                labels: ['HR Operations & Management', 'Data & Analytics', 'HRIS & Productivity Tools'],
                datasets: [{
                    label: 'Skill Distribution',
                    data: [50, 30, 20],
                    backgroundColor: ['#003F5C', '#7A5195', '#FFA600'],
                    borderColor: '#ffffff',
                    borderWidth: 4
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'bottom',
                        labels: {
                            font: {
                                size: 14
                            }
                        }
                    },
                    tooltip: {
                        callbacks: {
                            title: tooltipTitleCallback
                        }
                    }
                }
            }
        });

        const impactBarCtx = document.getElementById('impactBarChart').getContext('2d');
        const impactLabels = ['Employee Engagement Boost', 'HR Workflow Speed Increase', 'Time-to-Hire Reduction'];
        const wrappedImpactLabels = impactLabels.map(label => wrapLabel(label));

        new Chart(impactBarCtx, {
            type: 'bar',
            data: {
                labels: wrappedImpactLabels,
                datasets: [{
                    label: '% Improvement',
                    data: [10, 15, 20],
                    backgroundColor: ['#BC5090', '#EF5675', '#FF764A'],
                    borderRadius: 5
                }]
            },
            options: {
                indexAxis: 'y',
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    x: {
                        beginAtZero: true,
                        grid: {
                            display: false
                        },
                        ticks: {
                            callback: function(value) {
                                return value + '%'
                            }
                        }
                    },
                    y: {
                        grid: {
                            display: false
                        }
                    }
                },
                plugins: {
                    legend: {
                        display: false
                    },
                    tooltip: {
                        callbacks: {
                            title: tooltipTitleCallback,
                            label: function(context) {
                                return ` Improvement: ${context.raw}%`;
                            }
                        }
                    }
                }
            }
        });
    </script>
</body>
</html>
