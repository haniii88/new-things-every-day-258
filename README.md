function dailyLog251() {
  const returns = [
    "accepted",
    "rejected",
    "accepted",
    "pending",
    "accepted",
    "rejected",
    "pending",
    "accepted",
    "accepted",
    "rejected"
  ];
0
  const total = returns.length;

  const accepted = returns.filter(
    status => status === "accepted"
  ).length;

  const rejected = returns.filter(
    status => status === "rejected"
  ).length;

  const pending = returns.filter(
    status => status === "pending"
  ).length;

  console.log("Daily Product Returns Report");
  console.log("----------------------------");
  console.log(`Total Returns: ${total}`);
  console.log(`Accepted: ${accepted}`);
  console.log(`Rejected: ${rejected}`);
  console.log(`Pending: ${pending}`);
  console.log(
    `Acceptance Rate: ${(accepted / total * 100).toFixed(1)}%`
  );
}

dailyLog251();
